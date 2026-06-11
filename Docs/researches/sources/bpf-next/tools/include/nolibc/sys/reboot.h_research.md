# Research: sources/bpf-next/tools/include/nolibc/sys/reboot.h

Source group: `group-004421-0353b54b6902`
Grouped report: `Docs/researches/groups/group-004421-0353b54b6902_research.md`

## `sources/bpf-next/tools/include/nolibc/sys/reboot.h`
- Purpose: wraps `reboot(2)` behind a simpler `reboot(int cmd)` API.
- Important symbols: `_sys_reboot(magic1, magic2, cmd, arg)`, public `reboot(cmd)`.
- Dependencies: `../sys.h`, `<linux/reboot.h>` for magic constants and command values.
- Integration role: injects required `LINUX_REBOOT_MAGIC1/2` automatically, reducing call-site boilerplate.
- Risks/study notes: wrapper hardcodes `arg = NULL`; only the plain command form is supported here.
