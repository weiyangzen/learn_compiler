# Research: sources/bpf-next/arch/arc/include/asm/elf.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/elf.h`
Kernel-side ARC ELF definitions: selects `EM_ARCOMPACT` vs `EM_ARCV2`, defines module relocation types, ELF class/data, `ELF_ET_DYN_BASE`, platform init, and arch check hook. Integration role spans exec, module loader, and coredump behavior. Risk: any mismatch with UAPI ELF flags or toolchain expectations breaks userspace/module compatibility.
