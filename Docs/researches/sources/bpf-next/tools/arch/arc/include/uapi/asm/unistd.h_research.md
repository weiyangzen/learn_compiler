# Research: sources/bpf-next/tools/arch/arc/include/uapi/asm/unistd.h

Source group: `group-004412-36d466d05757`
Grouped report: `Docs/researches/groups/group-004412-36d466d05757_research.md`

## `sources/bpf-next/tools/arch/arc/include/uapi/asm/unistd.h`
- Purpose: ARC syscall-number/userspace ABI header adapted for tools.
- Important symbols/configuration: `__ARCH_WANT_*` feature flags, `sys_mmap2` alias, includes `asm-generic/unistd.h`, defines ARC-specific syscall numbers (`__NR_cacheflush`, `__NR_arc_settls`, etc.) and `__SYSCALL` mappings.
- Dependencies: asm-generic syscall header and wrapper-generation conventions.
- Integration role: supplies syscall numbering and declarations for tools that need ARC syscall ABI constants.
- Risks: unusual inclusion guard pattern allows double inclusion when `__SYSCALL` is defined; consumers must respect that convention.
- Study notes: comment explains the deliberate nonstandard guard behavior.
