# Research: sources/bpf-next/include/linux/audit.h

Source group: `group-003743-280c4fcde8de`
Grouped report: `Docs/researches/groups/group-003743-280c4fcde8de_research.md`

## `sources/bpf-next/include/linux/audit.h`
- Purpose: primary internal audit subsystem interface covering rule structures, runtime logging helpers, task context accessors, and syscall/object audit hooks.
- Important symbols/config: key data types include `struct audit_krule`, `struct audit_field`, `struct audit_sig_info`, `struct audit_ntp_data`, and `enum audit_nfcfgop`; `AUDIT_STATUS_ALL`, `AUDIT_TTY_*`, `AUDIT_CFG_LSM_*`, and inode-type flags define common audit state.
- Dependencies: pulls in scheduler/task state, ptrace, audit arch definitions, and UAPI audit/fanotify headers; many helpers depend on task fields like `task->loginuid`, `task->sessionid`, and `task->audit_context`.
- Integration role: heavy use of `#ifdef CONFIG_AUDIT` and `#ifdef CONFIG_AUDITSYSCALL` provides zero/NULL/no-op stubs when auditing is disabled, letting callers invoke audit hooks unconditionally with minimal runtime cost.
- Risks/study notes: behavior hinges on `audit_context()` and `audit_dummy_context()` fast paths, so understanding when hooks actually emit records is essential; `audit_syscall_exit()` depends on arch helpers from `<asm/syscall.h>`; the rule structures expose pointers to watch/tree/LSM state but not ownership semantics.
