# Research: sources/bcc/libbpf-tools/softirqs.bpf.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/softirqs.bpf.c`
eBPF program for softirq timing, supporting either aggregate counters (`counts[]`, `time[]`) or per-vector histograms (`hists[]`) in BSS. It stores one per-CPU start timestamp in the `start` percpu array, filters by `targ_cpu`, and converts ns to us unless `targ_ns` is set. A study point is the dual attach strategy (`tp_btf/*` and `raw_tp/*`); a risk is that the single per-CPU `start` slot can be overwritten if the same CPU observes overlapping/nested softirq entry/exit behavior.
