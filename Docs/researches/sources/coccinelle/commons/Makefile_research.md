# Research: sources/coccinelle/commons/Makefile

## Purpose
This Makefile declares the `commons` library name and then delegates all real build behavior to a shared parent makefile fragment.

## Important APIs/Data Structures
- Variable assignment:
  - `LIBRARY=commons`
- Inclusion:
  - `include ../Makefile.library`

## Control Flow
1. Make sets the local `LIBRARY` variable to `commons`.
2. It includes `../Makefile.library`.
3. The parent include presumably interprets `LIBRARY` and provides standard targets, compilation rules, and archive naming for the shared library build pattern.

## Dependencies
- Depends entirely on `../Makefile.library` for actual build logic.
- Assumes the parent make infrastructure understands the `LIBRARY` variable contract.

## Integration Points
- Serves as the `commons` package’s adapter into the repository-wide OCaml library build framework.
- Keeps per-directory Makefiles minimal while centralizing rule logic elsewhere.

## Risks
- Almost all behavior is implicit. Without reading the included makefile, maintainers must infer the real targets and variables.
- Changes to `../Makefile.library` can alter this library’s build behavior without any local diff here.

## Test/Build Signals
- The file’s minimalism is itself the signal: build consistency across libraries is expected to come from the shared included makefile.
- A successful `make` in this directory demonstrates that the central build template recognizes `LIBRARY=commons`.
