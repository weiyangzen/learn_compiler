# Research: sources/bpf-next/arch/mips/include/asm/sigcontext.h

Source group: `group-000784-e89c51c8c4ed`
Grouped report: `Docs/researches/groups/group-000784-e89c51c8c4ed_research.md`

## `sources/bpf-next/arch/mips/include/asm/sigcontext.h`
- Purpose: extends the UAPI signal context definition with `sigcontext32` for 64-bit or NABI32 kernels handling 32-bit user signal frames.
- Important symbols: `struct sigcontext32` preserves register/FPU state, DSP status, hi/lo accumulators, and legacy compatibility fields.
- Integration: part of signal delivery/return ABI glue between kernel signal code and 32-bit user processes on 64-bit-capable MIPS ABIs.
- Risks/study notes: comments mark multiple fields as unused or repurposed historical slots, so layout stability matters more than semantics; this is ABI-sensitive and should not be reordered.
