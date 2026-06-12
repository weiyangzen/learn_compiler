# Research: sources/gcc/libgcc/config/rs6000/aix-unwind.h

## Purpose
Provides AIX-specific fallback DWARF unwinding support for PowerPC signal frames and linker-generated register-save behavior.

## Important APIs/data structures
- Defines register numbers such as `R_LR`, `R_CR2`, `R_XER`, `R_FIRST_ALTIVEC`, `R_VRSAVE`, and `R_VSCR`.
- Provides `MD_FROB_UPDATE_CONTEXT` and `MD_FALLBACK_FRAME_STATE_FOR`.
- Defines AIX context helper types including `mstate_t`, `vstate_t`, `extended_context_t`, and `vmx_ucontext_t`.

## Control flow
- `MD_FROB_UPDATE_CONTEXT` performs instruction inspection near the saved LR to recover `r2` when unwind info omits it.
- `ucontext_for` recognizes known AIX signal trampoline instruction patterns and returns the associated `ucontext_t`.
- `ppc_aix_fallback_frame_state` maps saved GPRs, CR, XER, LR, IAR, FPRs, and optional VMX state into `_Unwind_FrameState`.

## Dependencies
- Includes AIX system headers such as `<signal.h>` and `<sys/machine.h>`.
- Depends on libgcc unwinder types and macros supplied by the surrounding unwind implementation.

## Integration points
- Included by libgcc unwinder code to recover stack state through AIX signal handlers and linker-generated call stubs.

## Risks
- Signal trampoline recognition is pattern-based and OS-version-specific.
- VMX recovery relies on extended-context markers and kernel conventions that may vary across AIX releases.

## Test/build signals
- Strong signals come from unwinding through signal handlers on 32-bit and 64-bit AIX, with and without VMX/FPU usage.
- Build must match the AIX system headers that define the expected context layouts.

