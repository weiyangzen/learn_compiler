# Research: sources/bcc/examples/tracing/hello_perf_output_using_ns.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/tracing/hello_perf_output_using_ns.py`
- Purpose: variant of the perf-output hello example that reports PID namespace-local PIDs using `bpf_get_ns_current_pid_tgid()`.
- Key symbols/config: substitutes current PID namespace `DEV` and `INO` values into BPF text at load time, reads into `struct bpf_pidns_info`, then emits `ns.pid`.
- Integration/risk/study notes: good study example of namespace-aware helper usage; depends on kernel support for that helper.
