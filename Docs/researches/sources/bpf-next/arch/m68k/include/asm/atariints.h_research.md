# Research: sources/bpf-next/arch/m68k/include/asm/atariints.h

Source group: `group-000759-0360fa175d3a`
Grouped report: `Docs/researches/groups/group-000759-0360fa175d3a_research.md`

## `sources/bpf-next/arch/m68k/include/asm/atariints.h`
- Atari interrupt source numbering and inline MFP register manipulation helpers. It maps source numbers to vectors, defines all ST-MFP/TT-MFP/SCC/VME source IDs, and provides `get_mfp_bit`/`set_mfp_bit`/`clear_mfp_bit` plus higher-level enable/disable/pending helpers.
- Integration role is platform IRQ masking/unmasking and timer use. Risk/study note: the inline helpers only operate on MFP-backed IRQ ranges and silently return for others, so SCC/VME users need separate handling.
