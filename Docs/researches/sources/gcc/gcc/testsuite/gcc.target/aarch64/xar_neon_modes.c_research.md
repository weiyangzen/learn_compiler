# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/xar_neon_modes.c

## Purpose
This file is a focused AArch64 Neon regression around `xar_neon_modes.c`. It exercises one intrinsic family or combine pattern so GCC's intrinsic expansion, vector lowering, and final instruction selection can be checked with exact assembler expectations.

## Important APIs/data structures
Named functions or wrappers include vector_size, xar_v16qi, xar_v8hi, xar_v4si, xar_v2di. Typedef surface includes v16qi, v8hi, v4si, v2di. File-scope objects that shape the test include v16qi, v8hi, v4si, v2di. Instruction mnemonics referenced by directives include xar, z0.b, z0.h, z0.s, z0.d.

## Control flow
The file keeps control flow minimal: assembler scan directives. That reduction is deliberate so GCC's combine, vector, addressing, or prologue/epilogue logic is the only meaningful variable under test.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks.

## Integration points
Integration is between the AArch64 ACLE/Neon headers, GCC middle-end simplification or vector lowering, and the AArch64 backend instruction selector. The final assembler scans are the integration checkpoint that confirms those layers agree.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. These tests are especially sensitive to lane numbering, endianness, immediate encoding boundaries, and missed combine opportunities.

## Test/build signals
`dg-do`: compile. `dg-options`: "-O2". `dg-final` checks: 4 directive(s), including { dg-final { scan-assembler {\txar\tz0.b, z[0-9]+.b, z[0-9]+.b, #6} } }, { dg-final { scan-assembler {\txar\tz0.h, z[0-9]+.h, z[0-9]+.h, #3} } }, { dg-final { scan-assembler {\txar\tz0.s, z[0-9]+.s, z[0-9]+.s, #23} } }. Primary signal: compile or assemble success plus the exact `scan-assembler` or diagnostic expectations embedded in the file.
