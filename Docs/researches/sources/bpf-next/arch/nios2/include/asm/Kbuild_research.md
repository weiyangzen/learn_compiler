# Research: sources/bpf-next/arch/nios2/include/asm/Kbuild

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/nios2/include/asm/Kbuild`
- Purpose/integration: declares exported/generated asm headers for the Nios II UAPI/build system.
- Key symbols/deps: generated syscall header `syscall_table_32.h` and multiple `generic-y` mappings to asm-generic headers.
- Study notes: shows which asm headers are arch-specific versus borrowed from generic infrastructure.
