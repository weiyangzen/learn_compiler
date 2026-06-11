# Research: sources/bpf-next/tools/include/nolibc/sys/prctl.h

Source group: `group-004421-0353b54b6902`
Grouped report: `Docs/researches/groups/group-004421-0353b54b6902_research.md`

## `sources/bpf-next/tools/include/nolibc/sys/prctl.h`
- Purpose: NOLIBC wrapper for `prctl(2)` with a raw syscall helper `_sys_prctl()` and errno-normalizing public `prctl()`.
- Important symbols: `_sys_prctl`, `prctl`; both take the 5-argument Linux ABI form.
- Dependencies: `../sys.h` for `__nolibc_syscall5`, `__NR_prctl`, `__sysret`; `<linux/prctl.h>` for option constants.
- Integration role: exposes process-control operations to nolibc consumers without libc.
- Risks/study notes: no typed overloads or convenience helpers, so option-specific pointer/integer conventions are entirely caller-managed.
