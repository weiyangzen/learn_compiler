# Research: sources/bison/data/skeletons/c++-skel.m4

## Purpose
`c++-skel.m4` is the dispatch skeleton for C++ parsers. It chooses which concrete C++ runtime skeleton to include based on parser mode and exposes the selected skeleton name to the rest of the expansion pipeline.

## Important APIs/Data Structures
- `b4_glr_if` and `b4_nondeterministic_if`: mode predicates used to switch from the default LALR skeleton to `glr.cc`.
- `b4_used_skeleton`: macro variable holding the selected implementation file.
- `b4_skeleton`: defaulted to the basename of `b4_used_skeleton` for identification output.
- `m4_include(b4_used_skeleton)`: final dispatch step.

## Control Flow
- If GLR mode or nondeterministic mode is enabled, the file defines `b4_used_skeleton` as `glr.cc`.
- Otherwise it defaults to `lalr1.cc`.
- It then derives a public skeleton name from the chosen path and includes the target skeleton.

## Dependencies
- The common Bison M4 environment that defines `b4_glr_if`, `b4_nondeterministic_if`, and `b4_skeletonsdir`.
- Concrete implementation skeletons `glr.cc` and `lalr1.cc`.

## Integration Points
- Serves as the entry point selected by packaging and runtime skeleton lookup when Bison generates a C++ parser.
- Couples parser mode selection to downstream C++ codegen without duplicating logic in the larger skeletons.

## Risks
- Dispatch is intentionally thin, so any new parser mode must be added here explicitly or it will silently fall back to `lalr1.cc`.
- The skeleton-name indirection must stay aligned with identification macros in included C++ skeletons.

## Test/Build Signals
- C++ grammar tests that toggle `%glr-parser` or nondeterministic parsing validate the branch to `glr.cc`.
- Standard C++ parser generation validates the default `lalr1.cc` path.
