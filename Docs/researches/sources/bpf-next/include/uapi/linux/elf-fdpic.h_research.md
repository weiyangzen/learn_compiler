# Research: sources/bpf-next/include/uapi/linux/elf-fdpic.h

Source group: `group-003869-f5816dcce4f5`
Grouped report: `Docs/researches/groups/group-003869-f5816dcce4f5_research.md`

## `sources/bpf-next/include/uapi/linux/elf-fdpic.h`
- FDPIC ELF support header built on `linux/elf.h`: defines 32/64-bit load-segment and load-map structs (`elf*_fdpic_loadseg`, `elf*_fdpic_loadmap`) and FDPIC loadmap version constants.
- Integration is specialized ELF loader/runtime support for FDPIC binaries; the key ABI feature is flexible-array segment lists, and the redundant `PT_GNU_STACK` define signals deliberate reuse of ELF program-header numbering.
