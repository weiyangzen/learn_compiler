# Research: sources/bpf-next/arch/arm64/include/asm/unistd.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/asm/unistd.h`
Purpose: arm64 syscall ABI policy header, selecting legacy/compat syscall wants and including the 64-bit syscall table.

Important symbols/configuration: `CONFIG_COMPAT` gates old ARM/compat syscall expectations and private compat SVC numbers like `__ARM_NR_compat_cacheflush`; always exposes `__ARCH_WANT_SYS_CLONE`, `__ARCH_WANT_NEW_STAT`, and `NR_syscalls`.

Dependencies/integration: includes generated `asm/unistd_64.h`; consumed by syscall wrappers, vDSO fallback code, and libc-facing UAPI layers.

Risks/study notes: small header, but these `__ARCH_WANT_*` flags control generic syscall table generation and compat glue, so accidental changes are ABI-visible.
