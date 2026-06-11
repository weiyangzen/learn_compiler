# Research: sources/bpf-next/lib/compat_audit.c

Source group: `group-003957-323807b0831a`
Grouped report: `Docs/researches/groups/group-003957-323807b0831a_research.md`

## `sources/bpf-next/lib/compat_audit.c`
- Purpose: compat-ABI syscall audit class data and compat syscall classifier.
- Important symbols: exported compat class arrays and `audit_classify_compat_syscall()`.
- Dependencies/config: uses `linux/audit_arch.h`, 32-bit syscall numbers from `asm/unistd32.h`, include-generated syscall-class headers.
- Integration role: companion to native `audit.c`, providing compat syscall grouping for mixed-ABI kernels.
- Risks: only explicit syscall cases get specialized classes; everything else falls back to `AUDITSC_COMPAT`.
- Study notes: data arrays are not `static`, unlike native file, because `audit.c` registers them when `CONFIG_AUDIT_COMPAT_GENERIC` is enabled.
