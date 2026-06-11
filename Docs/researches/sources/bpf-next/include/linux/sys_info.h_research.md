# Research: sources/bpf-next/include/linux/sys_info.h

Source group: `group-003817-2272506a7e30`
Grouped report: `Docs/researches/groups/group-003817-2272506a7e30_research.md`

## `sources/bpf-next/include/linux/sys_info.h`
- Purpose: interface for requesting kernel diagnostic/info dumps based on a bitmask.
- Important symbols/config: `SYS_INFO_*` mask bits cover tasks, memory, timers, locks, ftrace, panic console replay, all backtraces, and blocked tasks; APIs are `sys_info()` and `sys_info_parse_param()`, plus a sysctl handler when `CONFIG_SYSCTL` is enabled.
- Dependencies/integration: includes `sysctl.h`; likely wired into boot/sysctl/debug entry points elsewhere.
- Risks/study notes: mask bits are part of the visible contract, so adding/removing bits affects user/kernel interfaces. Actual output scope and locking cost are not visible here.
