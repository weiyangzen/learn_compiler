# Research: sources/bpf-next/arch/powerpc/include/asm/book3s/tlbflush.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/book3s/tlbflush.h`
Purpose: top-level Book3S TLB-flush include switch between 32-bit and 64-bit implementations. No local behavior.
Key symbols/config: `CONFIG_PPC64` selects `asm/book3s/64/tlbflush.h` or `32/tlbflush.h`.
Integration/risk/study: Consumers include this path and get width-specific semantics automatically.
