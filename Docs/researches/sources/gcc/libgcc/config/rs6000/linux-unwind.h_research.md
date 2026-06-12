# Research: sources/gcc/libgcc/config/rs6000/linux-unwind.h

## Purpose
Provides Linux-specific fallback unwinding, context fixups, and backchain tracing for PowerPC and PowerPC64 signal frames and stub sequences.

## Important APIs/data structures
- Defines register numbers `R_LR`, `R_CR2`, `R_CR3`, `R_CR4`, `R_VR0`, and `R_VRSAVE`.
- Declares signal-frame structs, `gcc_regs`, `gcc_vregs`, `gcc_ucontext`, and `trace_arg`.
- Provides `MD_FALLBACK_FRAME_STATE_FOR`, `MD_FROB_UPDATE_CONTEXT`, and `MD_BACKCHAIN_FALLBACK`.

## Control flow
- `get_regs` pattern-matches kernel signal trampolines to locate the saved register block for both 32-bit and 64-bit Linux variants.
- `ppc_fallback_frame_state` reconstructs CFA, saved GPR/FPR/CR/LR state, and optional vector state from the signal frame.
- `frob_update_context` repairs missing signal-frame flags and `r2` save information by reading nearby stub instructions.
- `ppc_backchain_fallback` walks ABI backchains to extend backtraces and special-cases signal trampolines to inject the interrupted PC.

## Dependencies
- Depends on PowerPC Linux kernel signal-frame layouts and generic libgcc unwinder structures.

## Integration points
- This is the core Linux rs6000 unwind adaptation layer, enabling reliable exception propagation and backtracing through signal handlers and linker stubs.

## Risks
- The code is tightly coupled to specific trampoline encodings, ELFv1/ELFv2 differences, endianness details, and ABI backchain layout.
- A kernel or linker change can invalidate the instruction-pattern logic without producing compile failures.

## Test/build signals
- High-value tests unwind and backtrace through signals, PLT calls, function-pointer calls, and mixed ELFv1/ELFv2 scenarios on both 32-bit and 64-bit PowerPC Linux.

