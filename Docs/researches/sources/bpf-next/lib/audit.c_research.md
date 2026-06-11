# Research: sources/bpf-next/lib/audit.c

Source group: `group-003957-323807b0831a`
Grouped report: `Docs/researches/groups/group-003957-323807b0831a_research.md`

## `sources/bpf-next/lib/audit.c`
- Purpose: native syscall audit classification and registration of syscall-class tables.
- Important symbols: static class arrays built from asm-generic include fragments; `audit_classify_arch()` distinguishes compat/native; `audit_classify_syscall()` maps notable syscalls to audit classes; `audit_classes_init()` registers tables at init.
- Dependencies/config: depends on `linux/audit.h`, syscall number macros from `asm/unistd.h`, and optional `CONFIG_AUDIT_COMPAT_GENERIC`.
- Integration role: feeds Linux audit filtering by grouping syscalls into read/write/chattr/signal/open/exec categories.
- Risks: classification coverage is explicit and sparse; unlisted syscalls fall back to `AUDITSC_NATIVE`, so behavior depends on external audit logic.
- Study notes: the include-generated arrays are effectively data ABI for audit class membership.
