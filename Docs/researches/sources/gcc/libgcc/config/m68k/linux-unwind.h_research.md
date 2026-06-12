# Research: sources/gcc/libgcc/config/m68k/linux-unwind.h

## Purpose
This header supplies Linux signal-frame fallback unwinding for m68k so the GCC unwinder can step across kernel-generated signal trampolines.

## Important APIs/Data Structures
- It defines a local `struct uw_ucontext` because the standard `<sys/ucontext.h>` shape is noted as unusable here.
- `MD_FALLBACK_FRAME_STATE_FOR` is set to `m68k_fallback_frame_state`.
- The core routine is `m68k_fallback_frame_state(struct _Unwind_Context *context, _Unwind_FrameState *fs)`.
- Register-save layout depends on `M68K_FP_SIZE`, which is `8` on ColdFire and `12` on other m68k variants.

## Control Flow
- The unwinder inspects the instruction words at the return address to detect either the classic `sigreturn` trampoline or the `rt_sigreturn` trampoline, with separate patterns for ColdFire and other cores.
- For the old-style frame it reads a `struct sigcontext *` from the third stack argument slot, sets CFA from `sc_usp`, and records saved offsets for integer and optionally floating-point registers.
- For the real-time frame it reads a `uw_ucontext *`, uses `uc_mcontext.gregs` as the saved register bank, and again fills `_Unwind_FrameState` offsets for the integer set and optional FP state.
- If neither trampoline pattern matches, the routine returns `_URC_END_OF_STACK`; otherwise it marks the frame as a signal frame and sets return column 24.

## Dependencies
- The code depends on Linux signal ABI structures, libgcc unwind internals, and target-specific distinctions among classic m68k, ColdFire, and uClinux.
- It is disabled entirely when `inhibit_libc` is defined.

## Integration Points
- This header plugs into the generic unwinder fallback hook so asynchronous signals do not terminate exception propagation or backtraces at the trampoline boundary.
- It directly maps Linux kernel/userspace signal-save layouts onto GCC's internal register-save model.

## Risks
- The implementation relies on exact instruction-pattern matching and manual structure layout knowledge, both of which are brittle across kernel or libc ABI changes.
- uClinux and ColdFire branches differ meaningfully, so missing platform-specific test coverage could leave only one variant correct.

## Test/Build Signals
- Meaningful signal comes from unwind/backtrace tests that cross a delivered signal on m68k Linux, including classic and RT signal paths.
- Build-time issues often surface when kernel headers or libgcc register-number conventions drift out of sync with this manual mapping.
