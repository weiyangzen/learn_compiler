# Research: sources/bpf-next/arch/powerpc/include/asm/seccomp.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/seccomp.h`
- PowerPC seccomp audit-architecture description header.
- It maps native and compat audit architecture IDs and syscall-table sizes based on `CONFIG_PPC64`, `CONFIG_COMPAT`, and endianness, and defines `__NR_seccomp_sigreturn_32`.
- Integration role is to plug PowerPC ABI identity into asm-generic seccomp logic so filters see the correct `AUDIT_ARCH_*` and architecture name strings.
- Study note: endianness is part of the arch identity here, so `ppc64le` and `ppc64` are intentionally distinct seccomp targets.
