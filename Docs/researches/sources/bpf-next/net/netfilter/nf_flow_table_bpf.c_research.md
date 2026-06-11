# Research: sources/bpf-next/net/netfilter/nf_flow_table_bpf.c

Source group: `group-004109-ed23b538b780`
Grouped report: `Docs/researches/groups/group-004109-ed23b538b780_research.md`

## `sources/bpf-next/net/netfilter/nf_flow_table_bpf.c`
- Purpose: exposes an unstable BPF/XDP kfunc for looking up conntrack flow-table entries from XDP programs.
- Important symbols/config: `struct bpf_flowtable_opts { s32 error; }`, `bpf_xdp_flow_lookup()`, internal `bpf_xdp_flow_tuple_lookup()`, BTF kfunc registration set `nf_ft_kfunc_set`, and `nf_flow_register_bpf()`.
- Dependencies/integration: uses `nf_flowtable_by_dev()`, `flow_offload_lookup()`, `flow_offload_refresh()`, BTF kfunc registration for `BPF_PROG_TYPE_XDP`, and XDP/BPF fib lookup tuple layout.
- Risks/study notes: interface is explicitly marked unstable. Callers must pass `opts_len == 4`; failures are reported by returning `NULL` and storing `-errno` in `opts->error`. The helper computes an L2 `proto` value but the lookup path shown does not use it, so device plus flow tuple appear to be the real key inputs.
