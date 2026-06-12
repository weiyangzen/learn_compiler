# Research: sources/gcc/gcc/testsuite/gcc.target/csky/fpuv3/fpv3_unordered.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/csky/fpuv3/fpv3_unordered.c` is a compile-only C-SKY FPV3 regression for fpv3 unordered. It keeps the source minimal so the backend must expose the intended floating-point instruction sequence under "-O2".

## Important APIs/Data Structures
- Defined functions: `func32, func64, func32z, func64z`.
- Target-facing builtins, intrinsics, or helper entry points under test: `__builtin_isunordered`.

## Control Flow
The source is organized as isolated helper bodies (func32, func64, func32z, func64z). Each function captures one operand shape, attribute combination, or builtin use, then lets the testsuite validate the emitted code rather than building a larger program.

## Dependencies
Direct `dg-options`: `"-O2"`. Skip filters: `"test is specific to ck860f" { csky-*-* } { "*" } { "-mcpu=ck860*f* -mfloat-abi=hard" "-mcpu=ck860*f* -mhard-float" }`.

## Integration Points
The main integration point is the C-SKY backend, especially FPV3 instruction selection and target-specific attributes. `dg-final` assembly scans make the emitted textual assembly part of the observable interface.

## Risks
Instruction-selection regressions can be masked by successful compilation if combine, reload, scheduling, or builtin expansion starts choosing a different but still legal-looking sequence.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2"`.
- `dg-skip-if`: `"test is specific to ck860f" { csky-*-* } { "*" } { "-mcpu=ck860*f* -mfloat-abi=hard" "-mcpu=ck860*f* -mhard-float" }`.
- `dg-final` and scan summary: 4 parsed final directive(s), 4 raw assembler scan(s), 0 counted scan(s), 0 negative scan(s), 0 warning marker(s), and 0 error marker(s).
