# Research: sources/bpf-next/tools/perf/arch/arm64/tests/dwarf-unwind.c

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/perf/arch/arm64/tests/dwarf-unwind.c`
- Purpose: arm64 analogue of ARM unwind sample builder.
- Important symbols: `sample_ustack()`, `test__arch_unwind_sample()`.
- Dependencies: perf sample/thread/map APIs and arm64 `perf_regs_load()`.
- Integration role: feeds generic unwind tests with arch-specific stack/register capture.
- Risks/study notes: same raw-current-stack-copy behavior and fixed-size cap as ARM version.
