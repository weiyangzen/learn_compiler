# Research: sources/bpf-next/arch/x86/include/asm/inat_types.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/inat_types.h`
Defines the small scalar types used by the instruction-attribute/decoder subsystem: `insn_attr_t`, `insn_byte_t`, `insn_value_t`. Pure type glue, but it is shared across decoding headers and should remain ABI-stable within that subsystem.
