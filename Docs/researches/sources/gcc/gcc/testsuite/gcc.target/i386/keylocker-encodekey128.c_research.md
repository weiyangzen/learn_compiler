# Research: sources/gcc/gcc/testsuite/gcc.target/i386/keylocker-encodekey128.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/keylocker-encodekey128.c` exercises Intel Key Locker intrinsics for keylocker encodekey128 and checks that GCC emits the expected instruction sequence and flag-handling glue.

## Important APIs/Data Structures
- Defined functions: `test_keylocker_9`.
- x86 intrinsic surface: `_mm_encodekey128_u32`.
- File-scope state or operands under test: `ctrl, h2, ret`.

## Control Flow
The file is organized as isolated helper routines (`test_keylocker_9`). Each routine encodes one operand shape or backend corner case, and 6 final assembly-scan directives decide whether lowering stayed within the intended instruction pattern.

## Dependencies
Included headers: `<immintrin.h>`. Direct compile options: `"-mkl -O2"`.

## Integration Points
The file integrates x86 builtin expansion with instruction selection for Key Locker opcodes, plus the surrounding register moves and flag materialization that the intrinsic ABI requires. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-mkl -O2"`.
- `dg-final` checks: 6 parsed directives, including 6 raw scans, 0 counted scans, 0 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `movdqa\[ \\t\]+\[^\\n\\r\]*, %xmm0, movl\[ \\t\]+\[^\\n\\r\]*, %eax, encodekey128\[ \\t\]+\[^\\n\]*%eax\[^\\n\\r\]*%eax, (?:movdqu|movups)\[ \\t\]+\[^\\n\]*%xmm0,\[^\\n\\r\]*, (?:movdqu|movups)\[ \\t\]+\[^\\n\]*%xmm1,\[^\\n\\r\]*16\[^\\n\\r\]*, (?:movdqu|movups)\[ \\t\]+\[^\\n\]*%xmm2,\[^\\n\\r\]*32\[^\\n\\r\]*`.
