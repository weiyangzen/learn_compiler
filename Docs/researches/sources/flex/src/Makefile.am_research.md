# Research: sources/flex/src/Makefile.am

## Purpose
This is the core build manifest for the flex executable, bootstrap scanner, generated skeleton headers, and optional `libfl` runtime library. It contains the project’s most important Automake rules for self-hosting and distribution.

## Important APIs/data structures
- Targets: `flex`, `stage1flex`, `stage1scan.c`, `stage2scan.c`, `stage2compare`, and `libfl.la`.
- Source groups: `COMMON_SOURCES`, `SKELINCLUDES`, `libfl_la_SOURCES`, and `indentfiles`.
- Cross-build overrides use `CC_FOR_BUILD`, `CPP_FOR_BUILD`, `CFLAGS_FOR_BUILD`, and `LDFLAGS_FOR_BUILD`.

## Control flow
- Builds `stage1flex` from `scan.l` plus common sources, then uses it to regenerate `stage1scan.c`.
- Builds the main `flex` binary either from pregenerated `stage1scan.c` or directly from `scan.l`, depending on bootstrap mode.
- Generates skeleton headers from `.skl` templates through `mkskel.sh` and validates them with `chkskel.sh`.
- `stage2compare` rebuilds the scanner with the final flex binary and compares it against `stage1scan.c` for bootstrap determinism.

## Dependencies
- Depends on Automake, libtool, M4, generated parser headers, skeleton scripts, and the portability allocators for some cross builds.
- Pulls configuration values from `configure.ac`.

## Integration points
- This file operationalizes the bootstrap/cross-build logic configured in `configure.ac`.
- It is exercised by CI targets like `make`, `make check`, and `make distcheck`.

## Risks
- Self-hosting build graphs are sensitive to dependency ordering and generated-file determinism.
- Cross-bootstrap branches have many variable overrides and are easy to regress.
- Skeleton generation must remain stable enough for `chkskel.sh` and bootstrap comparison to pass.

## Test/build signals
- `stage2compare` is the strongest signal in this subset: the project actively verifies that flex can regenerate its own scanner reproducibly.
- Installing `FlexLexer.h` and optionally `libfl.pc` shows the same Makefile handles both internal self-hosting and public deliverables.
