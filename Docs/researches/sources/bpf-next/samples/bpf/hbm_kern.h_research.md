# Research: sources/bpf-next/samples/bpf/hbm_kern.h

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/hbm_kern.h`
Kernel-side shared HBM helper header: includes required UAPI/kernel networking headers, declares maps `queue_state` and `queue_stats`, defines thresholds/conversion macros, packet metadata struct `hbm_pkt_info`, packet parsing helpers, queue initializers, and `hbm_update_stats`. It is the implementation backbone for both `hbm_out_kern.c` and `hbm_edt_kern.c`. Dependencies include cgroup local storage, socket/tcp helper APIs, ECN helpers, and `hbm.h`. Risks are verifier-facing complexity and hidden assumptions: partial header parsing via `bpf_skb_load_bytes`, `skb->sk` availability, and rate math constants are all encoded here.
