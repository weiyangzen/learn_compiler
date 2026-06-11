# Research: sources/bpf-next/include/linux/audit_arch.h

Source group: `group-003743-280c4fcde8de`
Grouped report: `Docs/researches/groups/group-003743-280c4fcde8de_research.md`

## `sources/bpf-next/include/linux/audit_arch.h`
- Purpose: small arch-facing companion header for audit syscall classification.
- Important symbols/config: `enum auditsc_class_t` enumerates syscall classes used by audit filtering (`NATIVE`, `COMPAT`, `OPEN`, `OPENAT`, `SOCKETCALL`, `EXECVE`, `OPENAT2`); exports `audit_classify_compat_syscall()`.
- Dependencies: declares external compat class arrays like `compat_write_class[]` and `compat_signal_class[]`; consumers need the matching definitions elsewhere.
- Integration role: separates architecture/ABI-specific syscall grouping from generic audit logic in `audit.h`/auditsc code.
- Risks/study notes: only compat-specific arrays are declared here, so native-class data must live elsewhere; consumers must keep enum/class tables synchronized with actual syscall numbering logic.
