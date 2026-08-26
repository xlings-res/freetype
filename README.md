# freetype

xlings-res payload for **`freetype`** — `libfreetype.so.6` plus headers and
`freetype2.pc`.

| | |
|---|---|
| version | `2.13.2` |
| upstream | https://downloads.sourceforge.net/project/freetype/freetype2/2.13.2/freetype-2.13.2.tar.xz |
| licence | FTL / GPL-2.0-or-later |
| sha256 | `a6c64a5008ec26917c769dd9840bf4f8d207e5a41f9ac48a8a9f2dc416af2664` |
| recipe | [`xim-pkgindex/pkgs/f/freetype.lua`](https://github.com/openxlings/xim-pkgindex/blob/main/pkgs/f/freetype.lua) |

## Rebuilt 2026-08-26 — same version, new bytes

The previous 2.13.2 asset was the index's only payload that did not use a flat
`lib/`: its libraries sat in `lib/x86_64-linux-musl/`, so every generic
sysroot helper needed a per-package exception
([xim-pkgindex#687](https://github.com/openxlings/xim-pkgindex/issues/687)).
It also carried two build-machine artefacts:

* `RUNPATH=/home/<user>/.xlings/subos/default/lib` — an absolute path on the
  machine that produced it;
* `prefix=/home/<user>/.xlings/data/xpkgs/fromsource-x-freetype/2.13.2` inside
  the shipped `freetype2.pc`, i.e. another home and another namespace.

The rebuild fixes all three. SONAME and `DT_NEEDED` are unchanged
(`libfreetype.so.6`, only `libc.so.6`), so it is a drop-in replacement for the
five recipes that pin `xim:freetype@2.13.2`.

## Build

```bash
git clone https://github.com/openxlings/xim-pkgindex && cd xim-pkgindex
xlings subos new gfxbuild && xlings subos use gfxbuild --global
xlings install gcc make ninja xim:python -y

# inside the subos, so meson's python3 shim resolves there
xlings subos use gfxbuild --cmd "env XLINGS_GFX_SUBOS=gfxbuild \
  bash .agents/tools/graphics/build-in-subos.sh \
    --name freetype --version 2.13.2 \
    --url https://downloads.sourceforge.net/project/freetype/freetype2/2.13.2/freetype-2.13.2.tar.xz \
    --system meson -- \
    -Dzlib=disabled -Dpng=disabled -Dharfbuzz=disabled -Dbrotli=disabled -Dbzip2=disabled"
```

The optional dependencies are disabled deliberately: it keeps the dependency
closure at `libc.so.6` alone, which is what the previous asset shipped and what
the recipe declares. Enabling png/zlib here would silently add runtime
dependencies the index does not resolve.

## What the harness guarantees

`build-in-subos.sh` reported `all 3 resolved input path(s) are ours` and
`no host references` — the input check as well as the payload check, which is
precisely what the old asset would have failed.
