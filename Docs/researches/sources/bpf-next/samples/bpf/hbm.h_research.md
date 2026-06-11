# Research: sources/bpf-next/samples/bpf/hbm.h

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/hbm.h`
Shared data definitions for HBM user/kernel sides: `struct hbm_vqueue` for local queue state and `struct hbm_queue_stats` for tunables plus accounting counters. Fields like `rate`, `stats`, `loopback`, `no_cn`, `sum_credit`, and `returnValCount[4]` are the ABI between `hbm.c` and the kernel programs. Integration-wise this header is the contract both sides must keep layout-compatible. Risk is ABI drift: bitfields and integer sizes matter directly because BPF maps serialize these structs.
