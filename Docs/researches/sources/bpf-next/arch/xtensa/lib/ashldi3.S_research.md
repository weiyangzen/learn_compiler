# Research: sources/bpf-next/arch/xtensa/lib/ashldi3.S

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/lib/ashldi3.S`
- Purpose: 64-bit arithmetic left-shift helper `__ashldi3`.
- Key symbols/config: endian-dependent aliases map high/low 32-bit halves to argument registers; shifts below 32 use `src`/`sll`, shifts >=32 move low into high and clear low.
- Dependencies/integration: compiler runtime helper exported for modules/toolchain-generated code.
- Risks/study notes: correctness hinges on Xtensa register/endianness calling convention for 64-bit values.
