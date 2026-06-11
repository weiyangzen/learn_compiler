# Research: sources/bpf-next/net/sched/sch_mqprio_lib.h

Source group: `group-004134-c5ec873824f5`
Grouped report: `Docs/researches/groups/group-004134-c5ec873824f5_research.md`

## `sources/bpf-next/net/sched/sch_mqprio_lib.h`
- Purpose: header exposing the shared mqprio helper API.
- Important symbols: prototypes for `mqprio_validate_qopt()`, `mqprio_qopt_reconstruct()`, and `mqprio_fp_to_offload()`.
- Dependencies: forward declarations for `net_device`, `netlink_ext_ack`, `tc_mqprio_qopt`, and offload structs/constants from included kernel headers.
- Integration role: establishes the narrow interface used by `sch_mqprio.c` and any other qdisc sharing this library.
- Risks: minimal code here; main ABI concern is keeping helper signatures aligned with callers and tc offload structs.
- Study notes: read together with `sch_mqprio_lib.c`; the header itself carries no extra policy.
