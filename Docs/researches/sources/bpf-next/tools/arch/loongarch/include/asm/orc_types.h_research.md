# Research: sources/bpf-next/tools/arch/loongarch/include/asm/orc_types.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/loongarch/include/asm/orc_types.h`
- Purpose: LoongArch ORC unwinder type definitions for stack-unwind metadata.
- Important symbols and deps: ORC base-register/type constants and `struct orc_entry` carrying stack/frame/return-address offsets, base regs, type, and signal flag.
- Integration/risk/study notes: unwind metadata layout is compact and bit-packed; consumers must preserve exact field meanings. Study the comments around `ORC_REG_PREV_SP` because they define the unwinder’s conceptual frame model.
