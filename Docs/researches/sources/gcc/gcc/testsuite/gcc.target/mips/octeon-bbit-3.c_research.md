# Research: sources/gcc/gcc/testsuite/gcc.target/mips/octeon-bbit-3.c

## Purpose
Force big-endian because for little-endian, combine generates this:. The file keeps the source small so DejaGnu can validate the backend through emitted assembly or diagnostics.

## Important APIs/data structures
Top-level functions: `f`.
Key typedefs: `ulong64`.
Tagged data structures: `struct bitfield_s`.

## Control flow
Top-level flow is split across 1 small function(s): `f`. Conditional flow appears in `f`, which is how the test forces compare, branch, bit-test, or fused arithmetic patterns.

## Dependencies
Backend configuration is primarily supplied by `-march=octeon -meb`. Target-mode helper macros visible in the source: `NOMIPS16`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface. The main integration point is the post-compilation scanner, which matches emitted assembly or dumps against fixed patterns to confirm backend behavior.

## Risks
Pattern-based assertions are brittle: harmless scheduler, combiner, register-allocation, or assembler pretty-printing changes can break the test without a user-visible regression. The file already encodes optimization or target exclusions, which means coverage is intentionally partial and regressions can hide outside the exercised option set.

## Test/build signals
- `dg-do`: `compile`.
- `dg-options`: `-march=octeon -meb`.
- Skip conditions: code quality test.
- Post-compile validation uses `assembler-not` x1; `assembler-times` x1. Representative patterns include `bbit`, `ext`.
