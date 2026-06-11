# Research: sources/bpf-next/tools/perf/util/spark.h

Source group: `group-004561-abdf98b9554e`
Grouped report: `Docs/researches/groups/group-004561-abdf98b9554e_research.md`

## `sources/bpf-next/tools/perf/util/spark.h`
- Purpose: tiny public header for sparkline rendering.
- Important symbols/config: `NUM_SPARKS` is fixed at `8`; `print_spark()` writes into a caller-owned buffer.
- Dependencies/integration: used by presentation code that wants inline trend visualization without owning rendering details.
- Risks/study notes: callers must size buffers for multibyte UTF-8 output, not just `numval` characters.
