# Research: sources/coccinelle/bundles/readme.txt

## Purpose
`bundles/readme.txt` explains why bundled OCaml package sources exist inside the Coccinelle tree and how they are expected to be used during builds.

## Important APIs/Data Structures
- No code APIs.
- Key data points:
  bundled packages are fallback copies used when system packages are unavailable,
  packages are mostly unmodified upstream tarballs,
  some packages carry small integration patches,
  PyCaml/Python support required special patching,
  some build rules assume Linux-style filename conventions.

## Control Flow
- This is explanatory text rather than executable logic.
- The operational flow it describes is:
  prefer system-installed packages by default,
  fall back to bundled sources when necessary,
  and be aware that some bundle builds are platform-assumption-heavy.

## Dependencies
- Refers conceptually to Coccinelle’s build system and bundled third-party OCaml packages.

## Integration Points
- Provides context for both the bundled PyML and `stdcompat` directories included in this work item.
- Explains why these vendored copies may diverge slightly from upstream and why maintainers might switch back to distribution packages when feasible.

## Risks
- The note explicitly calls out Linux-specific filename assumptions, which is a portability risk for these bundled builds.
- The PyCaml note indicates historically delicate Python 3 compatibility work, which is a maintenance risk.

## Test/Build Signals
- This file is a build-policy signal rather than an automated test artifact.
- It suggests that failures in bundled package builds may stem from platform assumptions, not only source defects.
