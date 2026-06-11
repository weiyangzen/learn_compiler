# Research: sources/bpf-next/tools/perf/tests/workloads/inlineloop.c

Source group: `group-004541-cd76e1cb68c7`
Grouped report: `Docs/researches/groups/group-004541-cd76e1cb68c7_research.md`

## `sources/bpf-next/tools/perf/tests/workloads/inlineloop.c`
Purpose: workload for inline-stack/unwind behavior, forcing `leaf` and `middle` to inline into a non-inlined `parent` while spinning until a signal fires. Important symbols are `leaf`, `middle`, `parent`, `done`, and `a`; risk is strong dependence on compiler honoring `always_inline`/`noinline` attributes as expected.
