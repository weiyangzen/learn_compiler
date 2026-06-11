# Research: sources/bpf-next/tools/perf/trace/beauty/clone.sh

Source group: `group-004541-cd76e1cb68c7`
Grouped report: `Docs/researches/groups/group-004541-cd76e1cb68c7_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/clone.sh`
Purpose: generator for the `clone_flags[]` string table by scraping `sched.h`. It depends on a specific `#define CLONE_* 0x...` regex and uses `ilog2(value)+1` indexing, so the emitted table assumes single-bit flag constants and will not represent composite values directly.
