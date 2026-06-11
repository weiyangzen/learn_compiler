# Research: sources/bpf-next/arch/s390/kernel/machine_kexec_reloc.c

Source group: `group-000868-343971c70d63`
Grouped report: `Docs/researches/groups/group-000868-343971c70d63_research.md`

## `sources/bpf-next/arch/s390/kernel/machine_kexec_reloc.c`
Purpose: applies individual s390 ELF relocation types for kexec purgatory images.

Important symbols/configuration: `arch_kexec_do_relocs()` supports direct, PC-relative, DBL-shifted, and `R_390_RELATIVE` relocations; unsupported types return `1`.

Dependencies: ELF relocation constants from `<linux/elf.h>`, s390 kexec ABI.

Integration role: called by `machine_kexec_file.c` after it resolves symbol/section addresses.

Risks: writes are raw and unvalidated beyond relocation type; range truncation is implicit in assignments, so callers rely on prior relocation selection/validation.

Study notes: this file is deliberately low-level; compare supported types with module relocation support in `module.c`.
