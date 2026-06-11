# Research: sources/bpf-next/tools/perf/tests/keep-tracking.c

Source group: `group-004538-117c0162377f`
Grouped report: `Docs/researches/groups/group-004538-117c0162377f_research.md`

## `sources/bpf-next/tools/perf/tests/keep-tracking.c`
- Purpose: validates that a dummy software event can keep tracking metadata flowing after another event in the evlist is disabled.
- Key symbols: `find_comm()` scans mmap buffers for `PERF_RECORD_COMM`; `test__keep_tracking()` opens `dummy:u` and `cpu-cycles:u`, enables comm tracking on the first evsel, then checks two phases: full enable/disable and partial disable of only the last evsel.
- Dependencies/integration: uses `record_opts`, `evlist__config`, `evlist__open`, `evlist__mmap`, `prctl(PR_SET_NAME)`, and per-evsel disable semantics.
- Risks/study notes: the test is runtime/environment dependent and uses self-observation of current process `COMM` records; it assumes ordering where the dummy event is first and the real event is last.
