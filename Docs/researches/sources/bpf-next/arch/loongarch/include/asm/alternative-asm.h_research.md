# Research: sources/bpf-next/arch/loongarch/include/asm/alternative-asm.h

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/alternative-asm.h`
Purpose: assembly-side alternative-instruction macros. Key items: `altinstruction_entry`, `ALTERNATIVE`, and `ALTERNATIVE_2` emit `.altinstructions` metadata and padded replacement sequences. Dependencies/integration: used by assembly code that wants feature-based runtime patching, paired with `alternative.h` and patching code elsewhere. Risks/study: descriptor layout must match `struct alt_instr`.
