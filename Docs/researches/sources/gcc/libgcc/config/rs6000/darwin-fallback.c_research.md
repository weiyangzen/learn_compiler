# Research: sources/gcc/libgcc/config/rs6000/darwin-fallback.c

## Purpose
Provides the fallback frame-state unwinder for 32-bit PowerPC Darwin by interpreting libc signal-return code and reconstructing saved machine context.

## Important APIs/data structures
- Defines register numbers `R_LR`, `R_CTR`, `R_CR2`, `R_XER`, `R_VR0`, `R_VRSAVE`, `R_VSCR`, and `R_SPEFSCR`.
- Implements `interpret_libc` plus local Darwin `ucontext` and machine-context structs.
- Integrates with the unwinder via `unwind.h` and `unwind-dw2.h`.

## Control flow
- `interpret_libc` symbolically executes a restricted subset of PowerPC instructions from the current PC until it reaches the first `sc` system call that would execute on return, tracking GPRs, LR, CTR, and CR state.
- The rest of the file maps Darwin signal frame flavor/layout variants to internal context structs and then populates `_Unwind_FrameState` from the recovered machine context.
- The interpreter refuses unsupported instructions or suspect memory interactions, causing fallback unwind failure instead of guessing.

## Dependencies
- Includes GCC internal headers plus Darwin system headers for signal-related types.
- Shares integration semantics with `darwin-unwind.h`.

## Integration points
- Used when standard DWARF info is insufficient to unwind through Darwin signal trampolines and libc frames.

## Risks
- Highly version-sensitive: it relies on code-reading actual libc/libsystem instruction sequences rather than a stable syscall ABI surface.
- The mini-interpreter supports only a constrained instruction set, so unknown variants can stop unwinding.

## Test/build signals
- High-value tests unwind through signals on supported Darwin/PowerPC builds and compare recovered PCs/registers against expected interrupted frames.

