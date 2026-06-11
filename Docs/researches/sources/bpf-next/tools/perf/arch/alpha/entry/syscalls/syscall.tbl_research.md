# Research: sources/bpf-next/tools/perf/arch/alpha/entry/syscalls/syscall.tbl

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/perf/arch/alpha/entry/syscalls/syscall.tbl`
- Purpose: Alpha syscall-number table consumed by perf tooling/generators.
- Important symbols/config: 4-column entries `<nr> common <name> <entry>` with many legacy `osf_*` compat names and `sys_ni_syscall` placeholders.
- Dependencies: kernel syscall-table parser conventions.
- Integration role: architecture metadata source for syscall-name/number handling within perf.
- Risks/study notes: sparse numbering and legacy aliases mean generators must preserve holes and obsolete names exactly.
