# Research: sources/bpf-next/arch/loongarch/include/asm/regdef.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/regdef.h`
- Purpose/keys: assembler register aliases (`zero`, `ra`, `sp`, `a0`…`s8`) matching LoongArch calling convention.
- Deps/role: used throughout handwritten asm.
- Risks/notes: pure ABI mapping; any mismatch would corrupt all asm code.
