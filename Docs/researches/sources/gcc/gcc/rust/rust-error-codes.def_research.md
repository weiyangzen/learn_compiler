# Research: sources/gcc/gcc/rust/rust-error-codes.def

## Purpose
Acts as the single source of Rust frontend error-code identifiers used to populate `enum class ErrorCode` in `rust-diagnostics.h`. It enumerates the supported `E####` codes, including markers for codes that are no longer emitted.

## Important APIs/data structures
- Repeated `ERROR(####)` macro invocations, intended to be included under different macro definitions.
- Inline comments indicating lifecycle status such as "this error code is no longer emitted by the compiler".

## Control flow
This file has no runtime control flow. Its compile-time flow is:
1. A consumer defines `ERROR(N)` appropriately.
2. The file is included.
3. The consumer undefines `ERROR`.

In `rust-diagnostics.h`, that creates enum variants like `ErrorCode::E0428`. Other consumers could, in principle, reuse the same def-file pattern for alternate tables or metadata.

## Dependencies
- No includes of its own.
- Consumed directly by `rust-diagnostics.h`.

## Integration points
- Any frontend pass reporting `ErrorCode` diagnostics depends on these macro entries existing.
- `rust-diagnostics.cc` uses the enum values generated from this file to format metadata such as `E####` descriptions and URLs.

## Risks
- It contains many legacy or no-longer-emitted codes, so presence in the enum does not imply active use.
- Because this is a def-file, accidental formatting or macro-shape changes can silently break consumers in non-obvious ways.
- There is no colocated descriptive metadata beyond the code number and occasional status comment.

## Test/build signals
- Build failures would surface quickly if the `ERROR(...)` macro pattern changed incompatibly with `rust-diagnostics.h`.
- The file itself has no runtime tests.
