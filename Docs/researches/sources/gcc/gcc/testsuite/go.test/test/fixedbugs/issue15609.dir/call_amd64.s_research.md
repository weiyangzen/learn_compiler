# Research: sources/gcc/gcc/testsuite/go.test/test/fixedbugs/issue15609.dir/call_amd64.s

## Purpose
This is the amd64 variant of the indirect-call regression test for Go issue 15609. It encodes the same pattern as the 386 file but with 64-bit pointer width.

## Important APIs/Data Structures
- Includes `textflag.h`.
- `DATA ·pointer(SB)/8, $·target(SB)` stores the target address in an 8-byte slot.
- `GLOBL ·pointer(SB),RODATA,$8` exports the readonly pointer.
- `TEXT ·jump(SB),NOSPLIT,$8` performs `CALL *·pointer(SB)` and returns.

## Control Flow
- `pointer` is statically initialized to `target`.
- `jump` makes an indirect call through the global pointer and then returns to its caller.
- `NOSPLIT` again avoids stack-split prologue logic.

## Dependencies
- Depends on Go assembler support for amd64 and the rest of the issue testcase directory.
- Architecture-specific due to 8-byte pointer sizing.

## Integration Points
- Mirrors `call_386.s` to cover the same bug class on a second architecture.
- Symbol naming must align with the Go test harness and any companion source declaring `target`.

## Risks
- Relies on exact assembler semantics for indirect `CALL` through global symbol references.
- As a tiny hand-written repro, its value is high but its context is almost entirely external.

## Test/Build Signals
- Success means the amd64 backend still handles the fixed bug scenario correctly.
- The file is intended as a build/runtime regression probe, not a standalone program.
