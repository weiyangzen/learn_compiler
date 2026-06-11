# Research: sources/bcc/examples/tracing/hello_perf_output.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/tracing/hello_perf_output.py`
- Purpose: “Hello World” rewritten to use `BPF_PERF_OUTPUT` instead of trace pipe.
- Key symbols/config: `struct data_t { pid, ts, comm }`, `events.perf_submit()`, Python callback converts monotonic ns timestamps into relative seconds.
- Integration/risk/study notes: standard starter example for structured perf events.
