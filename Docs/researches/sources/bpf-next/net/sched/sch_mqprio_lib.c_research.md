# Research: sources/bpf-next/net/sched/sch_mqprio_lib.c

Source group: `group-004134-c5ec873824f5`
Grouped report: `Docs/researches/groups/group-004134-c5ec873824f5_research.md`

## `sources/bpf-next/net/sched/sch_mqprio_lib.c`
- Purpose: shared validation and reconstruction helpers for mqprio-style qdiscs.
- Important symbols: `mqprio_validate_qopt()`, `mqprio_validate_queue_counts()`, `mqprio_qopt_reconstruct()`, `mqprio_fp_to_offload()`, internal `intervals_overlap()`.
- Dependencies: `struct net_device` queue topology (`real_num_tx_queues`, `tc_to_txq`, `prio_tc_map`) and `struct tc_mqprio_qopt_offload`.
- Integration role: centralizes queue-count validation, user-visible qopt reconstruction from live device state, and frame-preemption flag conversion to an offload bitmask.
- Risks: validation logic is sensitive to `real_num_tx_queues` rather than `num_tx_queues`; overlap allowance is caller-controlled; reconstruction only fills configured traffic classes.
- Study notes: this file is small but semantically important because `mqprio` policy correctness largely depends on these helpers.
