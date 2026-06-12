# Research: sources/gcc/gcc/testsuite/gcc.target/i386/keylocker-loadiwkey.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/keylocker-loadiwkey.c` exercises Intel Key Locker intrinsics for keylocker loadiwkey and checks that GCC emits the expected instruction sequence and flag-handling glue.

## Important APIs/Data Structures
- Defined functions: `test_keylocker_11`.
- x86 intrinsic surface: `_mm_loadiwkey`.
- File-scope state or operands under test: `ctrl`.

## Control Flow
The file is organized as isolated helper routines (`test_keylocker_11`). Each routine encodes one operand shape or backend corner case, and 5 final assembly-scan directives decide whether lowering stayed within the intended instruction pattern.

## Dependencies
Included headers: `<immintrin.h>`. Direct compile options: `"-mkl -O2"`.

## Integration Points
The file integrates x86 builtin expansion with instruction selection for Key Locker opcodes, plus the surrounding register moves and flag materialization that the intrinsic ABI requires. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-mkl -O2"`.
- `dg-final` checks: 5 parsed directives, including 5 raw scans, 0 counted scans, 0 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `movl\[ \\t\]+\[^\n\]*ctrl(\\(%rip\\))?\[^\n\r]*%eax, movdqa\[ \\t\]+\[^\n\]*k2(\\(%rip\\))?\[^\n\r]*%xmm1, movdqa\[ \\t\]+\[^\n\]*k3(\\(%rip\\))?\[^\n\r]*%xmm2, movdqa\[ \\t\]+\[^\n\]*k1(\\(%rip\\))?\[^\n\r]*%xmm0, loadiwkey\[ \\t\]+\[^\n\]*%xmm1\[^\n\r]*%xmm2`.
