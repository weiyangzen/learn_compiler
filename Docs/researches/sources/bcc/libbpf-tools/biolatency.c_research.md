# Research: sources/bcc/libbpf-tools/biolatency.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/biolatency.c`
- Purpose/role: configures filters/mode flags, chooses tracepoint flavor, attaches the BPF program, then periodically prints and clears histograms.
- Key points: `env` controls disk/cgroup/timestamp/queued/per-disk/per-flag/milliseconds modes; `has_block_rq_issue_single_arg()` inspects vmlinux BTF to adapt to kernel tracepoint prototypes. Risks/study notes: histogram interpretation depends on `print_log2_hists` consuming and deleting map entries every interval, and tracepoint autoload logic is sensitive to `probe_tp_btf("block_rq_insert")` behavior.
