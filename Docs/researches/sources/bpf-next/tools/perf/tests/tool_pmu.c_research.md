# Research: sources/bpf-next/tools/perf/tests/tool_pmu.c

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/tool_pmu.c`
Unit tests for parsing “tool PMU” pseudo-events with and without the explicit `tool/` PMU prefix. `do_test` builds an evlist, parses the string returned by `tool_pmu__event_to_str(ev)`, checks event counts, and ensures at least one parsed evsel is attached to a tool PMU with the expected config value. Dependencies are parse-events, evlist/evsel, and the tool PMU enumeration/helpers. Integration role is parser coverage for perf’s internal tool-generated event namespace. Risk is low; failures should point directly to parser or mapping regressions.
