# Research: sources/bcc/tools/bitesize.py

Source group: `group-000079-ccdddd6e3371`
Grouped report: `Docs/researches/groups/group-000079-ccdddd6e3371_research.md`

## `sources/bcc/tools/bitesize.py`
Purpose: histogram of block I/O sizes in KB grouped by issuing process name.
Important symbols/config: single tracepoint program on `block:block_rq_issue`; histogram key is `{name, log2(bytes/1024)}` stored in `BPF_HISTOGRAM(dist, struct proc_key_t)`.
Dependencies/integration: pure tracepoint-based BCC tool with no kprobe/kernel-version branching; user space blocks until Ctrl-C then prints histogram.
Risks/study notes: process grouping is by `args->comm`, not PID; histogram buckets use integer KB and `bpf_log2l`, so sub-KB requests collapse to lower buckets; no interval mode or filtering.
