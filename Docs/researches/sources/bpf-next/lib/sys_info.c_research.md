# Research: sources/bpf-next/lib/sys_info.c

Source group: `group-003982-01f7dcbc0e72`
Grouped report: `Docs/researches/groups/group-003982-01f7dcbc0e72_research.md`

## `sources/bpf-next/lib/sys_info.c`
- Purpose: parse, store, expose, and execute a bitmask-driven “dump system state” facility.
- Important symbols: `si_names[]`, `kernel_si_mask`, `sys_info_parse_param()`, sysctl handler pair, `sysctl_sys_info_handler()`, `__sys_info()`, and `sys_info()`.
- Dependencies/config: sysctl support under `CONFIG_SYSCTL`, bit helpers, string parsing via `strsep()`/`match_string()`, and dump facilities like `show_state()`, `show_mem()`, `ftrace_dump()`, and `trigger_all_cpu_backtrace()`.
- Integration role: lets kernel code or sysctl configuration choose bundles of debug dumps by name instead of wiring each callsite separately.
- Risks: `si_names` includes an empty string entry for `SYS_INFO_PANIC_CONSOLE_REPLAY`, so parse/readback intentionally omits it. Access to `kernel_si_mask` is unsynchronized and accepted as best-effort config state.
- Study notes: the user-facing ABI is the comma-separated names string; the execution path is just a bitmask-to-callback fanout.
