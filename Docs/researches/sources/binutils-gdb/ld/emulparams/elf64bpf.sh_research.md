# Research: sources/binutils-gdb/ld/emulparams/elf64bpf.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf64bpf.sh`
Purpose: eBPF 64-bit ELF configuration. Key config: selects BPF LE default, BE/LE format strings, page size, arbitrary text start `0x00400000`, `EMBEDDED=yes`. Dependencies/integration: minimalist BPF linker script settings. Risks/study: comment notes text start is arbitrary for now.
