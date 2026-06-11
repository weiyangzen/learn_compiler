# Research: sources/bpf-next/tools/perf/util/spark.c

Source group: `group-004561-abdf98b9554e`
Grouped report: `Docs/researches/groups/group-004561-abdf98b9554e_research.md`

## `sources/bpf-next/tools/perf/util/spark.c`
- Purpose: renders a compact sparkline string for a sequence of unsigned values.
- Important symbols/config: `SPARK_SHIFT` scales values into the `ticks[NUM_SPARKS]` lookup; `print_spark()` computes min/max, derives a bucket width `f`, and appends UTF-8 block characters with `scnprintf`.
- Dependencies/integration: depends only on `spark.h`, `linux/kernel.h`, and standard limits; it is a standalone formatting helper for UI/reporting code.
- Risks/study notes: output width is byte-based, not glyph-column-aware; the spark characters are multibyte UTF-8. If all values are equal, `f` is clamped to `1`, so all positions render the lowest bucket rather than a special flat marker.
