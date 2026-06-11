# Research: sources/bpf-next/include/uapi/linux/elf.h

Source group: `group-003869-f5816dcce4f5`
Grouped report: `Docs/researches/groups/group-003869-f5816dcce4f5_research.md`

## `sources/bpf-next/include/uapi/linux/elf.h`
- Core Linux ELF UAPI: base scalar types, program/section/dynamic/symbol/relocation/header structs for 32/64-bit ELF, machine-independent constants for program headers, dynamic tags, section flags, OSABI/class/data encodings, GNU properties, and a very large catalog of core-note types for multiple architectures.
- This header is central to binary tooling, loaders, crash dumps, and arch register-set export; study it as ABI ground truth, especially extended numbering (`PN_XNUM`), note namespaces, and machine-specific feature notes whose numeric stability matters across kernel/userspace.
