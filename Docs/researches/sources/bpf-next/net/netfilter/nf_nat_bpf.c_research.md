# Research: sources/bpf-next/net/netfilter/nf_nat_bpf.c

Source group: `group-004110-cdfc7a92dc47`
Grouped report: `Docs/researches/groups/group-004110-cdfc7a92dc47_research.md`

## `sources/bpf-next/net/netfilter/nf_nat_bpf.c`
- Purpose: exposes unstable NAT setup functionality to XDP and TC BPF programs via BTF kfuncs.
- Important symbols: `bpf_ct_set_nat_info()`, `nf_bpf_nat_kfunc_set`, `register_nf_nat_bpf()`.
- API behavior: accepts only newly allocated `nf_conn___init` objects, validates IPv4/IPv6 family, constructs `nf_nat_range2`, optionally fixes port, and calls `nf_nat_setup_info()`.
- Dependencies: BPF kfunc registration, conntrack BPF allocation API, NAT core.
- Integration role: bridges BPF control-plane code to NAT conntrack initialization without requiring stable UAPI guarantees.
- Risks: interface is explicitly unstable; `NF_DROP` from NAT setup becomes `-ENOMEM`, which callers must interpret carefully.
- Study notes: this file is small but important for the repo’s BPF-facing NAT ABI surface.
