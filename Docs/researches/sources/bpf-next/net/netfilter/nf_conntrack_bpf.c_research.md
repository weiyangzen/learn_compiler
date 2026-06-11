# Research: sources/bpf-next/net/netfilter/nf_conntrack_bpf.c

Source group: `group-004107-542d3fa1039b`
Grouped report: `Docs/researches/groups/group-004107-542d3fa1039b_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_bpf.c`
- Purpose: exposes unstable conntrack BPF kfuncs for XDP and TC (`SCHED_CLS`) programs to allocate, look up, insert, release, and mutate `nf_conn` objects.
- Important symbols/configuration: `struct bpf_ct_opts` is the ABI contract for netns/proto/zone/options; tuple parsing is centralized in `bpf_nf_ct_tuple_parse`; core helpers are `__bpf_nf_ct_alloc_entry`, `__bpf_nf_ct_lookup`, `bpf_ct_insert_entry`, `bpf_ct_release`, timeout/status setters, and the registered `BTF_KFUNCS` set.
- Dependencies/integration/risk/study notes: tightly coupled to conntrack core allocation/hash insert, BTF/verifier rules, and netns lookup by id. Risks are ABI instability by design, strict verifier lifetime rules (`KF_ACQUIRE/KF_RELEASE`), limited writable `nf_conn` surface (`mark` only via BTF access callback), and subtle netns ref handling when `netns_id >= 0`. Study tuple/options validation first, then object lifecycle from alloc to insert to release.
