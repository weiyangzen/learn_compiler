# Research: sources/bpf-next/tools/perf/arch/x86/tests/hybrid.c

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/tests/hybrid.c`
**Purpose:** Parser/attribute regression tests for x86 hybrid PMU event syntax. **Key symbols/config:** many `test__hybrid_*` helpers validate parsed `evlist/evsel` attributes for hardware, raw, cache, group, modifier, and PMU-specific event strings; `test__hybrid_events[]` is the case table; `test_event()` runs `parse_events()` and checks results; `test__hybrid()` skips when only one core PMU exists. **Dependencies/integration:** depends on event parser, PMU discovery, parse error reporting, and perf test harness. **Risks/study notes:** this is parser semantics coverage, not hardware counting coverage; good study entry if you need to understand how hybrid PMU names are encoded into `type/config/config1/config2`.
