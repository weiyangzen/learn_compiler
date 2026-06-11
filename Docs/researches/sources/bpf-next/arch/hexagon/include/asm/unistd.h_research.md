# Research: sources/bpf-next/arch/hexagon/include/asm/unistd.h

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/include/asm/unistd.h`
Purpose: arch syscall-selection knobs. Key items: enables legacy wants (`STAT64`, `CLONE`, `VFORK`, `FORK`), marks `sys_clone3` broken, then includes `uapi/asm/unistd.h`. Dependencies/integration: shapes generic syscall exposure. Risks/study: `__ARCH_BROKEN_SYS_CLONE3` signals partial ABI lag.
