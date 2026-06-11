# Research: sources/bcc/libbpf-tools/fsdist.bpf.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/fsdist.bpf.c`
- Purpose/role: generic filesystem operation latency histogram engine, with dummy attachment section names patched to real FS functions by userspace.
- Key points: `starts` maps TID to entry timestamps, `hists[F_MAX_OP]` is a BSS array of histograms, `probe_entry`/`probe_return` handle timing and log2 bucketing, and both kprobe and fentry/fexit section sets are present under `dummy_*` names. Risks/study notes: correct behavior depends entirely on userspace attaching the dummy sections to the right filesystem functions and choosing an FS whose op table matches this enum.
