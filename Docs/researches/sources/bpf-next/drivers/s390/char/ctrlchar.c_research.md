# Research: sources/bpf-next/drivers/s390/char/ctrlchar.c

Source group: `group-003153-bf3e1be73aca`
Grouped report: `Docs/researches/groups/group-003153-bf3e1be73aca_research.md`

## `sources/bpf-next/drivers/s390/char/ctrlchar.c`
- Purpose: shared handler for control-style console input prefixes like `^c`, `^d`, `^z`, and optional SysRq `^-x`.
- Important symbols/config: `ctrlchar_handle`; `schedule_sysrq_work`; global `ctrlchar_sysrq` under `CONFIG_MAGIC_SYSRQ`.
- Dependencies/integration: used by terminal drivers after ASCII conversion; maps to tty termios control chars via `INTR_CHAR`, `EOF_CHAR`, `SUSP_CHAR`; SysRq is deferred to workqueue context.
- Risks/study notes: SysRq path is explicitly marked “racy” and uses a shared static work item; only 2- or 3-byte control sequences are recognized.
