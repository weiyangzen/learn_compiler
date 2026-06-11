# Research: sources/bpf-next/tools/perf/arch/arm/entry/syscalls/syscall.tbl

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/perf/arch/arm/entry/syscalls/syscall.tbl`
- Purpose: ARM syscall table with `common/oabi/eabi` ABI distinctions and optional compat entrypoints.
- Important symbols/config: five-column format allows native plus OABI compat handler; preserves reserved/obsolete syscall slots.
- Dependencies: syscall-table generator/parser expectations.
- Integration role: source of ARM syscall metadata for perf tooling.
- Risks/study notes: ABI column semantics matter; comments document mutually exclusive `common/oabi/eabi` behavior that parsers must respect.
