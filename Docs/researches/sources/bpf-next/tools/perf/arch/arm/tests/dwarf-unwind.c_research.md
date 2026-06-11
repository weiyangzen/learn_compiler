# Research: sources/bpf-next/tools/perf/arch/arm/tests/dwarf-unwind.c

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/perf/arch/arm/tests/dwarf-unwind.c`
- Purpose: builds a synthetic user-regs + user-stack sample for ARM unwind tests.
- Important symbols: `sample_ustack()`, `test__arch_unwind_sample()`.
- Dependencies: perf sample/thread/map APIs plus arch `perf_regs_load()`.
- Integration role: architecture-specific hook feeding generic unwind test logic.
- Risks/study notes: copies raw userspace stack memory from current SP; assumes mapped readable stack and fixed `STACK_SIZE` cap.
