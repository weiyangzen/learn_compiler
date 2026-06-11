# Research: sources/bpf-next/tools/perf/arch/xtensa/entry/syscalls/syscall.tbl

Source group: `group-004439-bf0f10ccb37b`
Grouped report: `Docs/researches/groups/group-004439-bf0f10ccb37b_research.md`

## `sources/bpf-next/tools/perf/arch/xtensa/entry/syscalls/syscall.tbl`
- Purpose: syscall-number table for Xtensa, mapping numbers to ABI/name/entrypoint.
- Important symbols/configuration: four-column format (`number abi name entry`), reserved/available holes, and explicit time32/time64 transitions in later syscall slots.
- Dependencies/integration/risks: table-driven ABI input for generated syscall support; renumbering or accidental hole reuse would be externally visible and high risk.
