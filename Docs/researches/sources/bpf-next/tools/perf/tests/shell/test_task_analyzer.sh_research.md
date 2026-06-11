# Research: sources/bpf-next/tools/perf/tests/shell/test_task_analyzer.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/test_task_analyzer.sh`
Functional suite for `perf script report task-analyzer`. It records `sched:sched_switch`, then checks multiple flag combinations including `--ns`, rename/filter/highlight options, summaries, extended timings, and CSV/CSV-summary file output. Dependencies are libtraceevent support, Python-backed perf script report functionality, and local `perf.data` naming because the report tool currently assumes CWD input. Integration role is UX coverage for the task-analyzer script/report frontend. Study note: comments explicitly document the current `perf.data` CWD limitation.
