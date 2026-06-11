# Research: sources/bpf-next/samples/bpf/hbm_edt_kern.c

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/hbm_edt_kern.c`
EDT-based cgroup egress BPF program implementing HBM with virtual send timestamps instead of token credits. It looks up `queue_stats`, optionally bypasses loopback, derives packet metadata via `hbm_get_pkt_info`, updates per-cgroup local storage `queue_state` under `bpf_spin_lock`, sets `skb->tstamp`, and decides mark/drop/CWR behavior from future-send delay thresholds. Dependencies are all in `hbm_kern.h`: queue maps, helpers, thresholds, and stats updating. Risks are concurrency/latency tuning sensitivity and tight coupling to qdisc EDT semantics; incorrect threshold math directly changes packet loss/marking behavior.
