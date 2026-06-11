# Research: sources/bpf-next/arch/x86/include/asm/mpspec_def.h

Source group: `group-000915-8e9755588170`
Grouped report: `Docs/researches/groups/group-000915-8e9755588170_research.md`

## `sources/bpf-next/arch/x86/include/asm/mpspec_def.h`
- Purpose: raw Intel Multiprocessor Specification table layouts and constants.
- Key symbols/config: `SMP_MAGIC_IDENT`, `struct mpf_intel`, `struct mpc_table`, `struct mpc_cpu`, `struct mpc_bus`, `struct mpc_ioapic`, `struct mpc_intsrc`, `struct mpc_lintsrc`, bus-type strings, polarity/trigger enums.
- Dependencies/integration: consumed by MP parsing code and early SMP topology/IRQ routing discovery.
- Risks: packed-on-paper firmware structure definitions; field sizes and enum values are de facto firmware ABI.
- Study notes: use this as the reference when decoding legacy MP tables.
