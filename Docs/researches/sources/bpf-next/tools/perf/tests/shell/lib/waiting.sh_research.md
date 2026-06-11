# Research: sources/bpf-next/tools/perf/tests/shell/lib/waiting.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/lib/waiting.sh`
Polling utilities for asynchronous shell tests. `wait_for_threads`, `wait_for_perf_to_start`, `wait_for_process_to_exit`, and `is_running` watch `/proc` state or a debug-log file, using `tenths=date\ +%s%1N` as a time source and defaulting to 5s or 0.3s timeouts. Dependencies are `/proc`, `find`, `grep`, and `perf record -vvv` emitting the literal “perf record has started”. It integrates into long-running tests such as Intel PT and record-mode tests. Risks/study notes: timeout math is based on nanoseconds despite comments saying “tenths”; behavior assumes GNU `date` `%N` support and can spin aggressively.
