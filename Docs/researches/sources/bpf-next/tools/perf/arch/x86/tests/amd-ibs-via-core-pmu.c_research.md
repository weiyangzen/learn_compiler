# Research: sources/bpf-next/tools/perf/arch/x86/tests/amd-ibs-via-core-pmu.c

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/tests/amd-ibs-via-core-pmu.c`
**Purpose:** Verifies which precise events can be opened through the AMD IBS-op core PMU path. **Key symbols/config:** static `sub_tests[]` enumerate hardware/raw configs and expected validity; `event_open()` always requests `precise_ip = 1`; `test__amd_ibs_via_core_pmu()` checks open success/failure against expectations. **Dependencies/integration:** requires `ibs_op` PMU presence and real `perf_event_open` support. **Risks/study notes:** pure capability test, so failures may reflect kernel/PMU behavior rather than parser bugs.
