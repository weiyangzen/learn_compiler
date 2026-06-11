# Research: sources/bpf-next/arch/x86/include/uapi/asm/prctl.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/prctl.h`
Purpose: x86 `arch_prctl` command-number UAPI, covering FS/GS, CPUID control, xcomp permissions, tagged addressing, VDSO mapping, and shadow stack. Important symbols: `ARCH_SET_FS/GS`, `ARCH_GET/SET_CPUID`, `ARCH_REQ_XCOMP_*`, `ARCH_SHSTK_*`. Dependencies/integration: consumed by libc/runtime code and implemented in x86 arch syscall handling. Risks/study notes: numeric namespace is stable ABI; feature groups are heterogeneous and capability-dependent.
