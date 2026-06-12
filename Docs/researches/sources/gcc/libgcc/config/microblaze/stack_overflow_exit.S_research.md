# Research: sources/gcc/libgcc/config/microblaze/stack_overflow_exit.S

## Purpose
This file defines a simple failure path for MicroBlaze stack-overflow detection: record the current stack pointer in a global and exit the process.

## Important APIs/Data Structures
- Global object `_stack_overflow_error` stores one 32-bit word of diagnostic state.
- Function `_stack_overflow_exit` is the only executable entry point.
- The PIC variant uses `_GLOBAL_OFFSET_TABLE_` and stores through `_stack_overflow_error@GOTOFF`; the non-PIC variant writes the global directly.

## Control Flow
- When called, the routine stores the current stack pointer `r1` into `_stack_overflow_error`.
- It then branches directly to `exit` or `exit@PLT`, never returning through a normal call/return sequence.

## Dependencies
- The implementation depends on libc's `exit` symbol and, in PIC mode, on standard GOT/PLT relocation support.
- As with other MicroBlaze assembly files, Linux builds carry `.note.GNU-stack` metadata.

## Integration Points
- This helper is meant to be called from stack-protection or stack-limit checks elsewhere in the runtime/startup code.
- The global provides a minimal postmortem breadcrumb for code that wants to inspect where overflow was detected before the process terminates.

## Risks
- The diagnostic is intentionally minimal: only the raw stack pointer is recorded, with no thread-safety, no additional context, and no attempt to recover.
- Because the function unconditionally exits, any caller that invokes it from a context where libc is unusable or reentrancy matters may still fail ungracefully.

## Test/Build Signals
- Validation should cover both PIC and non-PIC builds and confirm that the recorded global matches the observed stack pointer at the failure site.
- Successful linkage against `exit` and correct GOT/PLT relocation handling are the main build signals.
