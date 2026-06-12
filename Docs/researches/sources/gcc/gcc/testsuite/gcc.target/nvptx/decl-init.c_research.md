# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/decl-init.c

## Purpose
This NVPTX testsuite file targets ABI parameter/return layout. The file is intentionally small and relies on testsuite directives as its primary observable contract.

## Important APIs/Data Structures
Important types or tagged objects: `ti_t`, `six`, `__attribute__`, `five`. File-scope state under observation: `__extension__ _Complex float cf = 1.0f + 2.0if`; `__extension__ _Complex double cd = 3.0 + 4.0i`. Attributes explicitly exercised include `packed`, `vector_size(16`. Representative backend artifacts include `.align 4 .u32 cf[2] = { 1065353216, 1073741824 };`, `.align 8 .u64 cd[2] = { 4613937818241073152, 4616189618054758400 };`, `.align 8 .u64 la[2] = { 72623859790382856, 1230066625199609624 };`, `.align 2 .u16 six1[3] = { 1, 2, 3 };`.

## Control Flow
Executable control flow is absent or trivial; the harness primarily observes compilation artifacts instead of runtime behavior.

## Dependencies
Option-sensitive behavior is driven by `{ dg-additional-options "-Wno-long-long" }`.

## Integration Points
The file plugs directly into the NVPTX backend path for ABI parameter/return layout. Success is judged through assembler-visible patterns such as `.align 4 .u32 cf[2] = { 1065353216, 1073741824 };`, `.align 8 .u64 cd[2] = { 4613937818241073152, 4616189618054758400 };`, `.align 8 .u64 la[2] = { 72623859790382856, 1230066625199609624 };` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct. The executable body is minimal, so most assurance comes from metadata and codegen checks rather than end-to-end behavior.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-additional-options "-Wno-long-long" }. Final checks: `{ dg-final { scan-assembler ".align 4 .u32 cf\\\[2\\\] = { 1065353216, 1073741824 };" } }`, `{ dg-final { scan-assembler ".align 8 .u64 cd\\\[2\\\] = { 4613937818241073152, 4616189618054758400 };" } }`, `{ dg-final { scan-assembler ".align 8 .u64 la\\\[2\\\] = { 72623859790382856, 1230066625199609624 };" } }`, `{ dg-final { scan-assembler ".align 2 .u16 six1\\\[3\\\] = { 1, 2, 3 };" } }`, `{ dg-final { scan-assembler ".align 2 .u16 six2\\\[6\\\] = { 4, 5, 6, 7, 8, 9 };" } }`, `{ dg-final { scan-assembler ".align 1 .u8 five1\\\[5\\\] = { 10, 11, 0, 0, 0 };" } }`, `{ dg-final { scan-assembler ".align 1 .u8 five2\\\[10\\\] = { 12, 13, 0, 0, 0, 14, 15, 0, 0, 0 };" } }`, `{ dg-final { scan-assembler ".align 16 .u32 vi\\\[4\\\] = { 16, 17, 18, 19 };" } }`.
