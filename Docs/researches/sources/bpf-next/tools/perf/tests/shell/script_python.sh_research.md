# Research: sources/bpf-next/tools/perf/tests/shell/script_python.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/script_python.sh`
Python analogue of the Perl test. It checks `libpython` support, generates a script with `perf script -g`, appends a `process_event` handler for generic events if missing, runs it, and checks for either `sched__sched_switch` or `param_dict` output. Dependencies are libpython-enabled perf and a recordable event. Integration role is script-generation/runtime coverage for Python callbacks. Study note: it explicitly compensates for generic-event script generation not creating `process_event`.
