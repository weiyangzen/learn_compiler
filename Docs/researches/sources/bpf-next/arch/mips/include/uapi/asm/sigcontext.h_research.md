# Research: sources/bpf-next/arch/mips/include/uapi/asm/sigcontext.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/uapi/asm/sigcontext.h`
- UAPI signal-context structures for O32 and N32/N64 ABIs, plus flags describing saved FP/extended context state.
- Important symbols: `USED_FP`, `USED_FR1`, `USED_HYBRID_FPRS`, `USED_EXTCONTEXT`, and ABI-specific `struct sigcontext` layouts including GPRs, FPRs, DSP/HI/LO state, and PC/FCSR fields.
- Risks/study notes: signal frame layout is strict userspace ABI; comments explicitly tie these structs to `asm-offsets.c` fragments, so any divergence would break signal delivery/return and debuggers.
