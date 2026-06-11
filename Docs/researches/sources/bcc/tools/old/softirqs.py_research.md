# Research: sources/bcc/tools/old/softirqs.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/old/softirqs.py`
Purpose: summarizes softirq execution time, optionally by CPU and as histograms. Important symbols: two alternate BPF templates (`bycpu` vs symbol-keyed), `start`, `iptr`, histogram `dist`, and manually enumerated softirq function list. Dependencies/integration: no tracepoints; instead attaches kprobes/kretprobes to known softirq handlers such as `net_rx_action` and `run_timer_softirq`. Risks/study notes: coverage depends on that hard-coded list and kernel naming; by-CPU mode uses CPU ID as hash key, otherwise IP/symbol; code contains no `--ebpf` arg despite checking `debug`.
