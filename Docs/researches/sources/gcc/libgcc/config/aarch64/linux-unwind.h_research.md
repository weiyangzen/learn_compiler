# Research: sources/gcc/libgcc/config/aarch64/linux-unwind.h

## Purpose
This header implements Linux-specific fallback unwinding for AArch64 signal frames, including special handling for SME ZA lazy-save state preserved in signal contexts.

## Important APIs/Data Structures
It defines `MD_FALLBACK_FRAME_STATE_FOR` as `aarch64_fallback_frame_state`. Important data structures mirror Linux kernel ABI layouts: `rt_sigframe`, `tpidr2_block`, `za_block`, and the chained `_aarch64_ctx` extension records identified by `FPSIMD_MAGIC`, `TPIDR2_MAGIC`, `ZA_MAGIC`, and `EXTRA_MAGIC`.

## Control Flow
The fallback handler first recognizes the signal restorer by matching the two instruction words `movz x8,#0x8b` and `svc 0`. It then rebuilds CFA and core GPR save locations from `sigcontext`, walks chained context-extension records to recover SIMD, TPIDR2, ZA, and nested extra-context lists, and if both TPIDR2 and ZA lazy-save data are present it copies saved ZA bytes into the user-provided lazy-save buffer. Finally it marks SP and PC save locations, sets the alternate return-address column, and flags the frame as a signal frame.

## Dependencies
It depends on `aarch64-unwind.h`, Linux `ucontext`/`sigcontext` ABI details, `memcpy`, and the kernel convention for `_aarch64_ctx` extension chaining.

## Integration Points
This is the Linux OS-specific extension to the generic AArch64 unwinder. It pairs directly with `__libgcc_arm_za_disable` and the SME save/restore helpers by reconstructing the lazy-save state the signal ABI preserves.

## Risks
This code is highly ABI-coupled. It assumes exact Linux signal-frame instruction sequences and context layouts, and it contains nuanced SME commentary because Linux does not commit lazy saves on signal entry. Any kernel ABI drift here would break asynchronous exception propagation through signal handlers.

## Test/Build Signals
Key signals are successful unwinding through signal handlers, correct recovery of SIMD and PC state, and correct copying of ZA lazy-save data into the buffer named by TPIDR2 metadata when exceptions escape signal handlers.
