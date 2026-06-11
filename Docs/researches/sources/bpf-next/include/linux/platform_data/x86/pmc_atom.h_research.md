# Research: sources/bpf-next/include/linux/platform_data/x86/pmc_atom.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/x86/pmc_atom.h`
Purpose: large Intel Atom PMC register-definition header. Key symbols: PCI IDs, MMIO register offsets/masks, wake-event bits, sleep timers, power-island status bits, D3 status bits, ACPI PM1 bits, and `pmc_atom_read()`. Integration role is low-level register map and bit definitions for Atom PMC drivers/debug code. Risks/study: many BYT/CHT-specific semantic differences are encoded in comments and bit names.
