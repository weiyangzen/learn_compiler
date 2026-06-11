# Research: sources/bpf-next/arch/arm/kernel/iwmmxt.h

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/iwmmxt.h`
- Purpose: assembler macro header encoding iWMMXt load/store and control-register instructions.
- Important symbols/config: register-number `.set` aliases, macros `wldrd`, `wldrw`, `wstrd`, `wstrw`; clang-only `tmrc`/`tmcr` shims and `wCon`.
- Dependencies: GNU assembler `.inst` support and compiler-conditional assembly.
- Integration role: isolates opaque opcode encodings so `iwmmxt.S` can use readable pseudo-instructions.
- Risks: raw opcode emission is ABI-sensitive and easy to break if register numbering or assembler expectations change.
- Study notes: clang path exists because integrated assembler handling differs for coprocessor/control syntax.
