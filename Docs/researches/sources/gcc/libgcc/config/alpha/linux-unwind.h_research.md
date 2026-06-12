# Research: sources/gcc/libgcc/config/alpha/linux-unwind.h

## Purpose
This header implements Linux-specific fallback unwinding for Alpha signal frames.

## Important APIs/Data Structures
It defines `MD_FALLBACK_FRAME_STATE_FOR` as `alpha_fallback_frame_state` and `MD_FROB_UPDATE_CONTEXT` as `alpha_frob_update_context`. It uses Linux `sigcontext` and `rt_sigframe` layouts.

## Control Flow
The fallback handler inspects the signal-restorer instruction sequence at `context->ra`, distinguishes `sigreturn` from `rt_sigreturn`, derives the saved `sigcontext`, rebuilds CFA from saved SP (`sc_regs[30]`), marks integer and FP registers as saved offsets, records saved PC in return-address column 64, and flags the frame as a signal frame. The follow-up `alpha_frob_update_context` marks signal frames explicitly when the S flag is absent.

## Dependencies
It depends on libc signal/ucontext headers and on exact Alpha Linux signal trampoline instruction encodings.

## Integration Points
This is the Alpha/Linux counterpart to the AArch64 FreeBSD/Linux unwind overlays and plugs into generic libgcc unwinding when no FDE is available.

## Risks
It is instruction-sequence and ABI-layout sensitive. Any kernel or libc change to signal restorer code or `sigcontext` layout would invalidate fallback unwinding.

## Test/Build Signals
Useful signals are correct exception propagation through signal handlers and proper recovery of GPRs, FPRs, and PC from both `sigreturn` and `rt_sigreturn` frames.
