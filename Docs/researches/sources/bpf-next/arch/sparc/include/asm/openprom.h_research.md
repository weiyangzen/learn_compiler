# Research: sources/bpf-next/arch/sparc/include/asm/openprom.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/openprom.h`
- Purpose: core OpenBoot PROM/romvec data structures and device-tree property formats.
- Key symbols/config: `struct linux_romvec`, PROM versioned device ops, node ops, memory-list and boot-arg structs, `linux_prom_*` register/range/PCI/intmap formats, and `PROMREG_MAX`/`PROMINTR_MAX`.
- Dependencies/integration: this is the firmware ABI substrate for both oplib variants and early boot/platform probing.
- Risks/study notes: many structs are version-specific or width-specific; this header is ABI-sensitive and must match firmware layout exactly.
