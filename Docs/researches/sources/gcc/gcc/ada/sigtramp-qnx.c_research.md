# Research: sources/gcc/gcc/ada/sigtramp-qnx.c

## Purpose
`sigtramp-qnx.c` implements QNX signal trampolines for multiple CPU families so GNAT can provide unwind metadata across signal frames.

## Important APIs/data structures
- Exported `__gnat_sigtramp`.
- Internal assembly target `__gnat_sigtramp_common`.
- Per-architecture register-number and offset tables for `__x86_64__` and `__aarch64__`.
- Common assembler/CFI macro blocks `COMMON_CFI`, `CFI_COMMON_REGS`, `SIGTRAMP_START`, `SIGTRAMP_BODY`, and `SIGTRAMP_END`.

## Control flow
The C wrapper converts incoming `ucontext_t *` to `mcontext_t *` and calls `__gnat_sigtramp_common`. The remainder is architecture-selected top-level assembly:
- On x86-64 it establishes `%r15` as CFA, describes saved registers via `.cfi_offset`, and calls the handler through `%rcx`.
- On AArch64 it uses a callee-saved register as CFA, maps interrupted registers and ELR through CFI, and calls the handler through `x3`.

## Dependencies
- Includes `<ucontext.h>` and `sigtramp.h`.
- Depends on QNX `mcontext_t` register layout for each supported CPU.

## Integration points
- Shared signal trampoline service for QNX GNAT runtimes.
- Supports the exception/backtrace path described in `sigtramp.h`.

## Risks
- Architecture-specific offsets and return-column choices must match both the ABI and QNX context structures.
- Unsupported or newly changed QNX layouts would compile only if guarded incorrectly, then unwind incorrectly at runtime.

## Test/build signals
- Build signals are successful compilation on supported QNX architectures.
- Runtime signals include handler execution and unwinder traversal through signal-delivery frames.
