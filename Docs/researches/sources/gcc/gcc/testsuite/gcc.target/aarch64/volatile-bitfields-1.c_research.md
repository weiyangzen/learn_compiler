# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/volatile-bitfields-1.c

## Purpose
This file checks AArch64 handling of volatile memory operations. The reduced source shape ensures the backend preserves required access width, ordering, or pair-load/store decisions when volatility blocks more aggressive optimization.

## Important APIs/data structures
Named functions or wrappers include foo. File-scope objects that shape the test include bits. Instruction mnemonics referenced by directives include ldrb.

## Control flow
The file keeps control flow minimal: assembler scan directives. That reduction is deliberate so GCC's combine, vector, addressing, or prologue/epilogue logic is the only meaningful variable under test.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks.

## Integration points
The file integrates C volatile semantics with AArch64 memory-operation lowering. It is checking that backend peepholes and pair-load/store formation do not violate the language-level access contract.

## Risks
The core risk is over-optimization around volatile accesses: merging, widening, or pair-forming operations in a way that changes the architecturally visible memory behavior.

## Test/build signals
`dg-do`: compile. `dg-options`: "-O2". `dg-final` checks: 1 directive(s), including { dg-final { scan-assembler "ldrb\[\\t \]+\[^\n\]*,\[\\t \]*\\\[\[^\n\]*\\\]" } }. Primary signal: compile or assemble success plus the exact `scan-assembler` or diagnostic expectations embedded in the file.
