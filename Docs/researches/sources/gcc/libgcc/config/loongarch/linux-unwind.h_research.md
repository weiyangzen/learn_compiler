# Research: sources/gcc/libgcc/config/loongarch/linux-unwind.h

## Purpose
This header adds Linux signal-frame fallback unwinding for LoongArch so DWARF2 exception handling can walk through signal trampolines.

## Important APIs/Data Structures
- It defines `MD_FALLBACK_FRAME_STATE_FOR` as `loongarch_fallback_frame_state`.
- The main routine is `loongarch_fallback_frame_state(struct _Unwind_Context *, _Unwind_FrameState *)`.
- Key data structures are `struct sigcontext`, a local `struct rt_sigframe`, and libgcc's `_Unwind_FrameState` register-save descriptors.

## Control Flow
- The unwinder inspects the code at `context->ra` and recognizes the Linux signal trampoline by matching exact instruction words for `li.d a7, 0x8b` followed by `syscall 0`.
- For a recognized real-time signal frame, it finds the embedded `ucontext_t`, reinterprets its machine context as `struct sigcontext`, and makes that the new CFA anchor.
- It then marks all 32 integer registers as saved at offsets within `sc->sc_regs`, records the saved PC through the alternate return-column slot, and marks the frame as a signal frame.

## Dependencies
- The code depends on Linux signal ABI headers `<signal.h>`, `<sys/syscall.h>`, and `<sys/ucontext.h>` and is skipped entirely when `inhibit_libc` is defined.
- It also depends on libgcc unwind internals such as `CFA_REG_OFFSET`, `REG_SAVED_OFFSET`, and `__LIBGCC_DWARF_ALT_FRAME_RETURN_COLUMN__`.

## Integration Points
- This hook lets libgcc unwind through asynchronous signal frames even when no normal DWARF CFI describes the kernel trampoline.
- It ties the LoongArch Linux kernel signal ABI directly into GCC's generic unwinder fallback mechanism.

## Risks
- Recognition is entirely instruction-pattern based, so kernel or libc trampoline changes can silently break unwinding until this header is updated.
- The implementation only handles the specific real-time signal frame shape it knows about; unknown trampolines correctly fall back to `_URC_END_OF_STACK` but lose unwinding continuity.

## Test/Build Signals
- There are no unit tests in the file; meaningful validation requires exception/unwind tests that cross a delivered signal on LoongArch Linux.
- Build failures are likely if kernel ABI headers drift or if the target's unwind register-number constants no longer match the saved context layout.
