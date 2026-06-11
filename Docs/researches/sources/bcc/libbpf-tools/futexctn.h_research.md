# Research: sources/bcc/libbpf-tools/futexctn.h

Source group: `group-000066-476ef6862744`
Grouped report: `Docs/researches/groups/group-000066-476ef6862744_research.md`

## `sources/bcc/libbpf-tools/futexctn.h`
Shared key/value schema for futex contention histograms. `struct hist_key` combines `pid_tgid`, futex user address, and optional `user_stack_id`; `struct hist` stores log2 slots, `comm`, contention count, total elapsed time, and min/max. `MAX_SLOTS` is 36 here, wider than some other tools, which affects histogram granularity and BPF map value size compatibility.
