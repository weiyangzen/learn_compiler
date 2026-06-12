# Research: sources/gcc/gcc/testsuite/gcc.target/i386/keylocker-pr123217.c

## Purpose
PR target/123217. In context, `sources/gcc/gcc/testsuite/gcc.target/i386/keylocker-pr123217.c` is an x86 GCC testsuite keylocker case.

## Important APIs/Data Structures
- Defined functions: `foo`.
- GCC builtins used directly: `__builtin_ia32_encodekey128_u32, __builtin_ia32_encodekey256_u32`.
- File-scope state or operands under test: `x, y`.
- GCC attributes that shape semantics: `__vector_size__(16`.

## Control Flow
The file is organized as isolated helper routines (`foo`). Each routine encodes one operand shape or backend corner case, and 0 final assembly-scan directives decide whether lowering stayed within the intended instruction pattern.

## Dependencies
Direct compile options: `"-mkl -O0"`.

## Integration Points
The file integrates x86 builtin expansion with instruction selection for Key Locker opcodes, plus the surrounding register moves and flag materialization that the intrinsic ABI requires.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes. Attribute-heavy cases depend on both frontend parsing and the backend honoring those attributes consistently.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-mkl -O0"`.
- No explicit `dg-final` assertions are embedded; success is compile or run completion under the harness.
