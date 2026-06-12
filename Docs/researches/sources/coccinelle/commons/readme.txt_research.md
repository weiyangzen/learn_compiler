# Research: sources/coccinelle/commons/readme.txt

## Purpose
`readme.txt` explains the packaging strategy for the `commons` directory. It describes why the project builds a base `common.cma` plus optional smaller `commons_xxx.cma` libraries instead of forcing all optional external dependencies into one mandatory build.

## Important APIs/data structures
- No executable APIs or code data structures.
- The important conceptual structures are:
  - `common.cma` as the baseline self-contained library;
  - optional `commons_xxx.cma` libraries for features that require external packages;
  - `features.ml.cpp` as a preprocessed indirection layer for optional-library availability.

## Control flow
- The document describes a build-time decision flow:
  - keep frequently useful helpers in `common.ml` without extra dependencies;
  - isolate optional functionality in smaller libraries;
  - use flags where possible;
  - where flags are insufficient for header/linker dependencies, preprocess `features.ml.cpp` during `configure` to select real or stub implementations.

## Dependencies
- Mentions optional packages such as Berkeley DB and MPI indirectly through the rationale.
- Assumes a `../configure` step runs the C preprocessor on `features.ml.cpp`.
- Explains why some third-party code is vendored directly into `ocamlextra` or `common.ml`.

## Integration points
- Guides maintainers on how to extend `commons` without bloating the core dependency set.
- Explains the architectural relationship between `common.ml`, vendored helpers in `ocamlextra`, and optional feature wrappers.
- Useful context for anyone modifying build scripts or splitting modules.

## Risks
- The mixed strategy of vendoring some code, inlining some code, and stubbing optional features can drift if not documented consistently elsewhere.
- Build logic depends on preprocess/configure discipline; mismatches between actual linked libraries and generated feature wrappers can create confusing failures.

## Test/build signals
- Strong build signal: this file is effectively a build-architecture note for the directory.
- It confirms that minimizing mandatory dependencies is an explicit design goal of the `commons` library.
