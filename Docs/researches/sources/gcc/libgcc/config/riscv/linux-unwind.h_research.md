# Research: sources/gcc/libgcc/config/riscv/linux-unwind.h

## Purpose
This header provides RISC-V Linux-specific unwind fallback logic for signal frames, plus optional shadow-stack unwind integration when the Zicfiss extension is enabled.

## Important APIs/Data Structures
- Includes `shadow-stack-unwind.h` when `__riscv_zicfiss` is defined.
- Defines `MD_FALLBACK_FRAME_STATE_FOR` as `riscv_fallback_frame_state`.
- Local `struct rt_sigframe { siginfo_t info; ucontext_t uc; }`.
- Fallback routine `riscv_fallback_frame_state(struct _Unwind_Context *, _Unwind_FrameState *)`.

## Control Flow
- The fallback routine checks whether the return PC points at the kernel signal-restorer instruction sequence (`li a7, 0x8b; ecall`), allowing for 2-byte alignment.
- If the signature does not match, it returns `_URC_END_OF_STACK`.
- If it matches, it interprets the current CFA as an `rt_sigframe`, extracts the embedded `sigcontext`, and populates unwind register-save offsets for all 32 GPRs.
- It marks the frame as a signal frame and stores the alternate return-address column from `gregs[0]`.

## Dependencies
- Requires libc headers unless `inhibit_libc` is set.
- Depends on Linux RISC-V signal-frame layout matching the local struct assumptions.
- Ties into libgcc unwinder internals via `_Unwind_Context`, `_Unwind_FrameState`, CFA macros, and return-column constants.

## Integration Points
- Included by the unwinder on Linux RISC-V builds so exceptions/backtraces can pass through signal handlers.
- Optional shadow-stack include augments unwinding when control-flow integrity shadow stack is present.

## Risks
- Signal-frame layout mismatches with the kernel would break unwinding through signals.
- The hardcoded restorer instruction signature is a fragile but intentional heuristic.
- Any change in alternate return-address column conventions would invalidate the saved-value setup.

## Test/Build Signals
- Key tests are unwinding through signal handlers, especially with async signals and with/without Zicfiss shadow stack enabled.
