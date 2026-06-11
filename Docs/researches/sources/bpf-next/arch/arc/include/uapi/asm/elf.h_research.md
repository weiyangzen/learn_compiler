# Research: sources/bpf-next/arch/arc/include/uapi/asm/elf.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/uapi/asm/elf.h`
User-visible ARC ELF flags and register-set types. It defines `EF_ARC_OSABI_*`, picks current OSABI based on GCC version, and sizes general-register sets from `user_regs_struct`. Risk: GCC-version-based `EF_ARC_OSABI_CURRENT` is a notable toolchain ABI dependency.
