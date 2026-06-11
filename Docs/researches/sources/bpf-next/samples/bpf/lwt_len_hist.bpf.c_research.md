# Research: sources/bpf-next/samples/bpf/lwt_len_hist.bpf.c

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/lwt_len_hist.bpf.c`
Modern `.bpf.c` sample for lightweight tunnel hooks: records `log2(skb->len)` histogram buckets in a pinned per-CPU hash map `lwt_len_hist_map`. It uses `vmlinux.h`, `LIBBPF_PIN_BY_NAME`, and simple `bpf_map_lookup_elem`/`update_elem` logic inside `SEC("len_hist")`. Integration role is a CO-RE-friendly BPF datapath sample consumed by the matching shell/user tools. Risk is low; the main study point is the newer libbpf map declaration style.
