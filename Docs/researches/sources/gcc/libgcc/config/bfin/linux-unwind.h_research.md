# Research: sources/gcc/libgcc/config/bfin/linux-unwind.h

## Purpose
This header provides Blackfin-specific fallback DWARF2 unwinding logic for Linux signal frames. Its job is to recognize a signal-return frame pattern and synthesize register save locations so exception unwinding can cross asynchronous signal boundaries.

## Important APIs/Data Structures
- Include-time hook: `#define MD_FALLBACK_FRAME_STATE_FOR bfin_fallback_frame_state`.
- Main function: `static _Unwind_Reason_Code bfin_fallback_frame_state(struct _Unwind_Context *context, _Unwind_FrameState *fs)`.
- Local signal-frame model: `struct rt_sigframe { int sig; siginfo_t *pinfo; void *puc; char retcode[8]; siginfo_t info; ucontext_t uc; }`.
- Uses Linux `struct sigcontext` fields such as `sc_r0..sc_r7`, `sc_p0..sc_p5`, `sc_fp`, `sc_i*`, `sc_b*`, `sc_l*`, `sc_m*`, `sc_rets`, `sc_pc`, `sc_retx`, `sc_astat`, `sc_seqstat`, `sc_lt*`, `sc_lc*`, `sc_lb*`.

## Control Flow
The function inspects bytes at `context->ra` to detect the Blackfin `rt_sigreturn` trampoline sequence. If the pattern does not match, it returns `_URC_END_OF_STACK`. On a match, it interprets `context->cfa` as an `rt_sigframe`, reaches the saved `sigcontext`, computes the new CFA from `sc_usp`, and populates `fs->regs` with saved-offset descriptions for a large set of general, pointer, loop, and status registers. It sets return-address column 35 and returns `_URC_NO_REASON`.

## Dependencies
- Disabled entirely when `inhibit_libc` is defined.
- Includes `<signal.h>` and `<sys/ucontext.h>`.
- Depends on libgcc unwinder structs and enums supplied by `unwind-dw2.c` infrastructure.
- Assumes Linux Blackfin signal trampoline encoding and `sigcontext` layout.

## Integration Points
- Plugged into the generic unwinder via `MD_FALLBACK_FRAME_STATE_FOR`.
- Bridges kernel signal-frame layout to libgcc’s internal unwind register model.
- Used only when normal DWARF unwind info cannot describe the frame.

## Risks
- The PC-pattern match is architecture- and kernel-convention-specific; any trampoline encoding change breaks unwinding silently.
- Register coverage is incomplete for `A0`, `A1`, and `CC`, noted by the in-file `FIXME`.
- Layout assumptions about `ucontext_t` and `sigcontext` are libc/kernel sensitive.

## Test/Build Signals
- The `#ifndef inhibit_libc` guard is the main build signal that this logic is only available in libc-enabled environments.
- The explicit opcode check against the signal-return sequence shows this is runtime frame sniffing, not metadata-driven unwinding.
- The long register-offset table indicates the unwinder expects precise architectural state recovery across signals.
