# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/extract_3.c

## Purpose
Checks scalar extraction from fixed-width SVE vectors. The generated accessors read a specific lane and rely on assembler scans to confirm GCC chooses the expected `umov`, `fmov`, `dup`, or full-SVE lane extraction sequence depending on lane position and endianness.

## Important APIs/data structures
Visible helpers or generated entry points include vector_size. Key macros include EXTRACT, TEST_ALL. Header dependencies visible in the file are <stdint.h>. Important instruction mnemonics referenced by the checks are fmov, umov, dup, ext.

## Control flow
Control flow is intentionally minimal. Macros expand into many small wrappers whose only real operation is a shuffle, extract, or ACLE call, leaving the assembly directives to validate how GCC lowers each case.

## Dependencies
The test depends on the GCC DejaGnu harness through `dg-do`, `dg-options`, and `dg-final` directives. It includes <stdint.h>. `stdint.h` supplies fixed-width element types so lane sizes are explicit.

## Integration points
The file integrates ACLE or builtin vector operations with the AArch64 SVE backend. It is specifically checking the transition from frontend vector semantics to concrete lane, predicate, gather, or fixed-width load/store instructions.

## Risks
The usual risk is silent backend drift: a legal-looking transformation could still choose the wrong instruction form, mishandle a boundary case, or regress only for one lane width. The biggest hazards are choosing the wrong scalar move instruction, mishandling lane 0 vs nonzero lanes, or failing to exploit the fixed 128-bit case.

## Test/build signals
`dg-do`: assemble { target aarch64_asm_sve_ok }. `dg-options`: "-O -msve-vector-bits=1024 --save-temps". `dg-final` checks: 38 directive(s), including { dg-final { scan-assembler-times {\tfmov\tx[0-9]+, d[0-9]+\n} 6 { target aarch64_little_endian } } }, { dg-final { scan-assembler-times {\tumov\tx[0-9]+, v[0-9]+\.d\[0\]\n} 2 { target aarch64_big_endian } } }, { dg-final { scan-assembler-times {\tumov\tx[0-9]+, v[0-9]+\.d\[1\]\n} 1 } }. The file is primarily compile/assemble-time and validates backend output through assembler regexes or `check-function-bodies` patterns.
