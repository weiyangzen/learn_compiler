# Research: sources/bpf-next/tools/perf/arch/arm/util/unwind-libunwind.c

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/perf/arch/arm/util/unwind-libunwind.c`
- Purpose: map libunwind ARM register IDs to perf’s ARM register IDs.
- Important symbols: `libunwind__arch_reg_id()`.
- Dependencies: libunwind constants, perf regs header, debug output.
- Integration role: adapter for libunwind-backed stack unwinding.
- Risks/study notes: invalid inputs are logged and return `-EINVAL`; mapping is explicit and limited to core registers.
