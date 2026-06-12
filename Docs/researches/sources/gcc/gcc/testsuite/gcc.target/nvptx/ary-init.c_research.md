# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/ary-init.c

## Purpose
This NVPTX testsuite file targets target backend code generation. The file is intentionally small and relies on testsuite directives as its primary observable contract.

## Important APIs/Data Structures
File-scope state under observation: `char ca1[2] = {'a', 'b'}`; `short sa1[2] = { 1, 2 }`; `int ia1[2] = { 3, 4 }`; `long long la1[2] = { 5, 6 }`; `char ca2[2][2] = {'A', 'B', 'C', 'D'}`; `short sa2[2][2] = { 7, 8, 9, 10 }`. Representative backend artifacts include `.align 1 .u8 ca1[2] = { 97, 98 };`, `.align 2 .u16 sa1[2] = { 1, 2 };`, `.align 4 .u32 ia1[2] = { 3, 4 };`, `.align 8 .u64 la1[2] = { 5, 6 };`.

## Control Flow
Executable control flow is absent or trivial; the harness primarily observes compilation artifacts instead of runtime behavior.

## Dependencies
Option-sensitive behavior is driven by `{ dg-additional-options "-Wno-long-long" }`.

## Integration Points
The file plugs directly into the NVPTX backend path for target backend code generation. Success is judged through assembler-visible patterns such as `.align 1 .u8 ca1[2] = { 97, 98 };`, `.align 2 .u16 sa1[2] = { 1, 2 };`, `.align 4 .u32 ia1[2] = { 3, 4 };` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct. The executable body is minimal, so most assurance comes from metadata and codegen checks rather than end-to-end behavior.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-additional-options "-Wno-long-long" }. Final checks: `{ dg-final { scan-assembler " .align 1 .u8 ca1\\\[2\\\] = { 97, 98 };" } }`, `{ dg-final { scan-assembler " .align 2 .u16 sa1\\\[2\\\] = { 1, 2 };" } }`, `{ dg-final { scan-assembler " .align 4 .u32 ia1\\\[2\\\] = { 3, 4 };" } }`, `{ dg-final { scan-assembler " .align 8 .u64 la1\\\[2\\\] = { 5, 6 };" } }`, `{ dg-final { scan-assembler " .align 1 .u8 ca2\\\[4\\\] = { 65, 66, 67, 68 };" } }`, `{ dg-final { scan-assembler " .align 2 .u16 sa2\\\[4\\\] = { 7, 8, 9, 10 };" } }`, `{ dg-final { scan-assembler " .align 4 .u32 ia2\\\[4\\\] = { 11, 12, 13, 14 };" } }`, `{ dg-final { scan-assembler " .align 8 .u64 la2\\\[4\\\] = { 15, 16, 17, 18 };" } }`.
