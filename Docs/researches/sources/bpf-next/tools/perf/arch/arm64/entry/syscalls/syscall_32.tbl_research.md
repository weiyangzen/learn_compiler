# Research: sources/bpf-next/tools/perf/arch/arm64/entry/syscalls/syscall_32.tbl

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/perf/arch/arm64/entry/syscalls/syscall_32.tbl`
- Purpose: AArch32 compat syscall table for arm64.
- Important symbols/config: `<nr> <abi> <name> <entry> [compat entry]`, mostly mirroring native ARM EABI syscalls but with explicit compat handlers where arm64 differs.
- Dependencies: syscall table parsers/generators.
- Integration role: syscall metadata source for perf when handling 32-bit compat tasks on arm64.
- Risks/study notes: comments state sync relationship with ARM native table; drift would cause naming/dispatch inconsistencies.
