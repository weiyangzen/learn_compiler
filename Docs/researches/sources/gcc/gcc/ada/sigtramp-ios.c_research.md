# Research: sources/gcc/gcc/ada/sigtramp-ios.c

## Purpose
`sigtramp-ios.c` provides the iOS/AArch64 signal trampoline implementation used to make unwinding and backtracing skip over signal frames and resume at the interrupted user frame.

## Important APIs/data structures
- Internal trampoline symbol `___gnat_sigtramp_common`.
- DWARF CFI construction macros such as `CFI_DEF_CFA`, `COMMON_CFI`, `COMMON_LONG_CFI`, and `CFI_COMMON_REGS`.
- Register/offset constants for the iOS `ucontext_t` / `mcontext` layout, including `UC_MCONTEXT_SS`, `CFA_REG`, `BASE_REG`, and `REG_OFFSET_*`.

## Control flow
The file is almost entirely top-level assembler generation. It defines a signal-frame procedure whose body saves local frame state, loads the saved interrupted stack pointer into the chosen CFA register, uses another register as the base for CFI expressions, calls the real handler, then restores and returns. The surrounding `.cfi_*` directives describe where each interrupted register can be recovered from the signal context.

## Dependencies
- Includes `<sys/ucontext.h>` and `sigtramp.h`.
- Assumes the iOS AArch64 signal context layout encoded in the constant offsets.

## Integration points
- Implements the low-level trampoline strategy described in `sigtramp.h`.
- Used by higher-level GNAT signal handling when kernel-provided unwind info is insufficient for desired backtrace behavior.

## Risks
- Offset constants are ABI-sensitive to Apple signal-context layout.
- The emitted CFI is dense and manually curated; errors cause unwinding to recover the wrong frame state.

## Test/build signals
- Build signal is successful assembly and linkage for the iOS toolchain.
- Runtime signal is correct stack unwinding through signal handlers into interrupted code on iOS/AArch64.
