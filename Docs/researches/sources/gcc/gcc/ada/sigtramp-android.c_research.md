# Research: sources/gcc/gcc/ada/sigtramp-android.c

## Purpose
`sigtramp-android.c` implements `__gnat_sigtramp` for Android. It either routes through a handcrafted ARM unwind trampoline or directly calls the signal handler on targets where kernel CFI is sufficient.

## Important APIs/data structures
- Exported `__gnat_sigtramp(int, void *, void *, __sigtramphandler_t *)`.
- Internal trampoline symbol `__gnat_sigtramp_common` when `__SETUP_CFI` is enabled.
- Uses `ucontext_t` and `struct sigcontext` to extract the machine context on ARM.

## Control flow
Compile-time selection drives behavior:
- On ARM, `__gnat_sigtramp` converts the incoming `ucontext_t` to `uc_mcontext` and calls the assembly trampoline, which supplies unwind metadata before calling the real handler.
- On non-ARM Android targets, `__gnat_sigtramp` simply invokes `handler(signo, si, ucontext)`.

## Dependencies
- Includes `sigtramp.h`.
- On ARM includes `<sys/ucontext.h>` and the assembly helper header `sigtramp-android-asm.h`.

## Integration points
- Used by GNAT signal-handling code that wants unwinding to jump from signal machinery back into interrupted user code.
- Shares the generic contract documented in `sigtramp.h`.

## Risks
- ARM behavior depends on exact `ucontext_t`/`sigcontext` layout assumptions.
- The split between direct-call and trampoline mode means target misdetection changes unwinding behavior materially.

## Test/build signals
- Build signals are successful compilation on ARM and non-ARM Android.
- Runtime signals include correct signal delivery and unwind/backtrace behavior across signal frames on ARM.
