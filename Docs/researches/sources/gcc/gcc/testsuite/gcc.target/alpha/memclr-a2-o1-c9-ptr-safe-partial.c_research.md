# Research: sources/gcc/gcc/testsuite/gcc.target/alpha/memclr-a2-o1-c9-ptr-safe-partial.c

## Purpose
This file is an Alpha memory-operation regression. It uses `__builtin_memcpy`, `__builtin_memset`, or closely related addressing patterns to verify that GCC chooses the intended aligned, unaligned, safe-partial, or BWX-specific load/store sequence.

## Important APIs/data structures
Header dependencies visible in the file are "memclr-a2-o1-c9-ptr.c". Project-local include coupling is sources/gcc/gcc/testsuite/gcc.target/alpha/memclr-a2-o1-c9-ptr.c.

## Control flow
The file keeps control flow minimal: assembler scan directives. That reduction is deliberate so GCC's combine, vector, addressing, or prologue/epilogue logic is the only meaningful variable under test.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks. It includes "memclr-a2-o1-c9-ptr.c". Local file coupling appears via sources/gcc/gcc/testsuite/gcc.target/alpha/memclr-a2-o1-c9-ptr.c.

## Integration points
Integration is between generic builtin expansion, Alpha alignment analysis, and Alpha-specific load/store patterns such as BWX or safe-partial sequences. The test verifies that the middle end preserves enough structure for the backend to choose the intended instruction family.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. Alignment classification and partial-access safety are the critical edges because the wrong load/store family can mis-handle unaligned tails or require unavailable ISA extensions.

## Test/build signals
`dg-do`: compile. `dg-options`: "-mbwx -msafe-partial". Skip/target gating is present through 1 directive(s). `dg-final` checks: 5 directive(s), including { dg-final { scan-assembler-times "\\sstb\\s\\\$31,1\\\(\\\$16\\\)\\s" 1 } }, { dg-final { scan-assembler-times "\\sstw\\s\\\$31,2\\\(\\\$16\\\)\\s" 1 } }, { dg-final { scan-assembler-times "\\sstw\\s\\\$31,4\\\(\\\$16\\\)\\s" 1 } }. Primary signal: compile or assemble success plus the exact `scan-assembler` or diagnostic expectations embedded in the file.
