# Research: sources/bpf-next/tools/arch/x86/include/asm/inat_types.h

Source group: `group-004414-27cf9c8bd714`
Grouped report: `Docs/researches/groups/group-004414-27cf9c8bd714_research.md`

## `sources/bpf-next/tools/arch/x86/include/asm/inat_types.h`
- Minimal type layer for the instruction-attribute system: `insn_attr_t`, `insn_byte_t`, `insn_value_t`.
- Shared by attribute tables and the decoder, keeping tools-side code independent of kernel typedefs. No logic here; the main study value is that all higher layers assume `insn_attr_t` is a plain `unsigned int`.
