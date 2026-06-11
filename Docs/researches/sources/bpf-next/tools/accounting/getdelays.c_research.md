# Research: sources/bpf-next/tools/accounting/getdelays.c

Source group: `group-004412-36d466d05757`
Grouped report: `Docs/researches/groups/group-004412-36d466d05757_research.md`

## `sources/bpf-next/tools/accounting/getdelays.c`
- Purpose: reference/demo utility for fetching per-pid, per-tgid, per-cgroup, or per-cpumask taskstats data, optionally including IO accounting and context-switch counts.
- Important symbols/configuration: netlink helpers, `get_family_id()`, `print_delayacct()`, version-sensitive print macros, `print_cgroupstats()`, option parsing in `main()`.
- Dependencies: generic netlink, taskstats, cgroupstats, optional fork/exec/sigwait flow for measuring a child command.
- Integration role: exercises the taskstats userspace ABI directly and documents version-dependent field availability in comments/macros.
- Risks: large amount of manual netlink parsing, duplicated macros, and ad hoc control flow. It uses the taskstats family ID for cgroupstats commands too. `strcpy(name, TASKSTATS_GENL_NAME)` assumes target fits fixed buffer. Output macros mix integer and floating conversions heavily.
- Study notes: the version-compatibility comment is valuable for understanding when newer delay min/max/timestamp fields are safe to read.
