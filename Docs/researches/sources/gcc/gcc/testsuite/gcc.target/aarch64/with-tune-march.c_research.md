# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/with-tune-march.c

## Purpose
This file checks how AArch64 tuning and target-selection options interact. It keeps a tiny function body so the testsuite can confirm `-march`, `-mcpu`, `-mtune`, or tune-config plumbing changes backend selection without unrelated optimization noise.

## Important APIs/data structures
Named functions or wrappers include foo.

## Control flow
The file keeps control flow minimal: assembler scan directives. That reduction is deliberate so GCC's combine, vector, addressing, or prologue/epilogue logic is the only meaningful variable under test.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks.

## Integration points
Integration runs through option parsing and AArch64 tuning tables. The source body is only a probe; the real contract is how the selected march/mcpu/mtune setting changes the backend decision space.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. These tests are especially sensitive to lane numbering, endianness, immediate encoding boundaries, and missed combine opportunities.

## Test/build signals
`dg-do`: compile { target { tune_cortex_a76 } }. `dg-options`: none. `dg-final` checks: 2 directive(s), including { dg-final { scan-assembler "//.tune cortex-a76" } }, { dg-final { scan-assembler ".arch armv8.6-a" } }. Primary signal: compile or assemble success plus the exact `scan-assembler` or diagnostic expectations embedded in the file.
