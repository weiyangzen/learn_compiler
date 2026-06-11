# Research: sources/bpf-next/tools/perf/arch/arm64/entry/syscalls/syscall_64.tbl

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/perf/arch/arm64/entry/syscalls/syscall_64.tbl`
- Purpose: arm64/generic modern syscall-number table with ABI tags like `common`, `32`, `64`, `time32`, and arch-private ranges.
- Important symbols/config: multi-ABI duplicate entries per number, reserved gaps, special arch-specific slots 244-259.
- Dependencies: parser must understand tag semantics, duplicate-number rows, and optional compat entry points.
- Integration role: authoritative syscall metadata for arm64 perf tooling.
- Risks/study notes: more structurally complex than simpler tables; generators must preserve per-tag dispatch, not assume unique syscall number rows.
