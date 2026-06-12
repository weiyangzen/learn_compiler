# Research: sources/coccinelle/install.txt

## Purpose
This document describes how to build, install, package, and run Coccinelle, including supported OCaml versions, optional features, distro-specific dependencies, Flatpak packaging, and relevant make targets.

## Important APIs/Data Structures
- Supported OCaml range: 4.11.0 through 5.3.0 in this snapshot.
- Platform-specific dependency lists for Debian/Ubuntu, Fedora, Arch, and Gentoo.
- Build commands: `./autogen`, `./configure`, `make`, `make install`.
- Optional configuration flags such as `--without-python`, `--disable-ocaml`, `--disable-pcre-syntax`.
- Important make targets including `opt-only`, `byte-only`, `world`, `all-release`, `check`.

## Control Flow
The document first enumerates dependencies and caveats, then walks through compilation, Flatpak build instructions, configuration flags, useful make targets, runtime dependencies, additional tooling, uninstall steps, and an OCaml debugging tip. It distinguishes optional bundled features from system-provided packages and notes compatibility hazards such as Python 3.13 on Fedora.

## Dependencies
It documents dependencies on OCaml toolchains, menhir, PCRE2, Python headers, parmap, documentation tools, and runtime tools like `diff`, `glimpse`, `pdftk`, and `graphviz`.

## Integration Points
The CLI driver in `enter.ml` and packaging manifest in `extra/flatpak/...yaml` both align with documented runtime and packaging expectations. The document also mentions generated `coccilib.cmi`, which connects directly to `ocaml/coccilib.ml`.

## Risks
This file can drift from the actual build system or supported toolchain versions. Its runtime dependency list also reflects operational assumptions that may not be enforced automatically by configure checks.

## Test/Build Signals
The file itself is a major build signal because it enumerates the supported toolchain and test target `make check`. Any discrepancy between this document and actual build behavior is a high-value maintenance issue.
