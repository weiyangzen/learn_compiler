# Research: sources/gcc/gcc/ada/sigtramp-arm-qnx.c

## Purpose
`sigtramp-arm-qnx.c` implements the ARM/QNX variant of `__gnat_sigtramp`, including a custom assembly stub that supplies unwind information for signal contexts.

## Important APIs/data structures
- Exported `__gnat_sigtramp`.
- Internal assembly entry `__gnat_sigtramp_common`.
- Uses `ucontext_t`, `mcontext_t`, and `mcontext->cpu` to locate the register set passed to the assembler.

## Control flow
The C entry point is a small optimized wrapper: it extracts `uc_mcontext`, then calls `__gnat_sigtramp_common` with the real handler plus a fifth argument pointing at `mcontext->cpu`. The assembler stub then encodes unwind rules telling the unwinder how to restore registers from that register block before calling the real signal handler.

## Dependencies
- Includes `<signal.h>`, `<ucontext.h>`, and `sigtramp.h`.
- Relies on ARM assembler directives like `.fnstart`, `.save`, and `.movsp`.

## Integration points
- Serves both signal delivery and unwinding/backtrace needs for QNX ARM GNAT runtimes.
- Follows the generic trampoline model documented in `sigtramp.h`.

## Risks
- Strongly dependent on QNX ARM `ucontext_t`/`mcontext_t` layout.
- The hand-authored unwind metadata must stay aligned with both the stub body and unwinder interpretation.

## Test/build signals
- Build signal is successful assembly and linkage of the generated stub.
- Runtime signals are correct handler dispatch and ability to unwind past signal frames into interrupted code.
