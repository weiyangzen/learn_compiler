# Research: sources/bison/data/local.mk

## Purpose
`data/local.mk` is the Automake fragment that packages Bison's runtime assets. It defines which documentation, parser skeletons, M4 support files, and XSLT transforms are installed as package data.

## Important APIs/Data Structures
- `dist_pkgdata_DATA`: ships general data files such as `data/README.md` and the default CSS.
- `skeletonsdir` and `dist_skeletons_DATA`: declare the installed parser skeleton inventory.
- `m4sugardir` and `dist_m4sugar_DATA`: install bundled M4 support libraries.
- `xsltdir` and `dist_xslt_DATA`: install XML/XSLT conversion utilities.

## Control Flow
- The file is declarative rather than procedural.
- It first lists generic package data, then enumerates skeletons for C, C++, GLR, Java, and helper skeleton components.
- A second append extends `dist_skeletons_DATA` with experimental D-language support.
- It finishes by exporting M4 sugar helpers and XSLT files under their own install directories.

## Dependencies
- Automake distribution variables and install rules.
- The actual files under `data/`, `data/skeletons/`, `data/m4sugar/`, and `data/xslt/`.
- Configuration conditionals elsewhere in the build that decide which installed assets are consumed during tests and parser generation.

## Integration Points
- The file is the packaging bridge between checked-in skeleton sources and the runtime files Bison installs for end users.
- It makes the listed skeleton subset available to the generator at runtime via `$(pkgdatadir)/skeletons`.
- D support is surfaced here even though it is labeled experimental, which means installation can outpace default build coverage.

## Risks
- A missing file in any `dist_*_DATA` list becomes a distribution failure rather than a compile failure.
- The installed skeleton inventory must stay synchronized with dispatch skeletons and configure-time feature support.
- Experimental D assets are always distributed, so stale support can be shipped even when local toolchains do not exercise it.

## Test/Build Signals
- `make dist` and `make distcheck` validate that every listed file exists and is packaged correctly.
- Runtime parser generation tests indirectly verify that installed skeleton paths and names remain stable.
