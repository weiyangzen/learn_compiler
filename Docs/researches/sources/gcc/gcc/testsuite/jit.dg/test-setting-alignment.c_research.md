# Research: sources/gcc/gcc/testsuite/jit.dg/test-setting-alignment.c
## Purpose
Validates explicit alignment metadata on globals and locals, including reflection of local alignment before and after mutation and corresponding assembler layout.

## Important APIs/Data Structures
Uses global `foo`, a one-field struct `Type`, local `bar`, `gcc_jit_lvalue_set_alignment`, and `gcc_jit_lvalue_get_alignment`. Compilation is directed to assembler output.

## Control Flow
`create_code` creates global `foo` and sets alignment `8`, creates struct type `Type`, emits `main`, allocates local `bar`, confirms its default reported alignment is `0`, sets it to `16`, confirms the new value, and returns the struct field value. No runtime verifier exists.

## Dependencies
Depends on `libgccjit.h` and `harness.h`; target is restricted to `x86_64`.

## Integration Points
This tests both the front-end reflection API for variable alignment and backend preservation of that alignment in assembly.

## Risks
Alignment metadata can be ignored, normalized, or represented differently across platforms. The local alignment signal also depends on stack-frame layout choices.

## Test/Build Signals
The assembler must exist and match platform-specific global alignment directives plus a stack access offset consistent with 16-byte local alignment.
