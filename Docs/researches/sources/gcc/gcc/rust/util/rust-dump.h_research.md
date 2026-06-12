# Research: sources/gcc/gcc/rust/util/rust-dump.h

## Purpose
This header defines a tiny indentation helper used by textual dump code for AST, HIR, and related intermediate representations.

## Important APIs/data structures
- `class Indent` with:
  - stream insertion operator that emits `tabs` copies of `'\t'`
  - `increment()`
  - `decrement()`
- Internal state: `size_t tabs = 0`.

## Control flow
- The friend `operator<<` constructs a string of tab characters on demand and writes it to the output stream.
- `decrement()` asserts that the indentation depth is not already zero before subtracting one.

## Dependencies
- Includes `rust-system.h` for assertions and standard stream/string facilities.

## Integration points
- Intended for IR dump and debugging code so different dumpers can share consistent indentation behavior without duplicating counters.

## Risks
- It always uses tabs rather than spaces, so output formatting is fixed.
- There is no RAII guard for balanced increment/decrement pairs; callers must maintain discipline manually.

## Test/build signals
- No selftests are defined.
- Assertions catch underflow in checking-enabled builds.
