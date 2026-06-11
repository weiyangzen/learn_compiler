# Research: sources/bpf-next/tools/testing/selftests/bpf/verifier/ld_abs.c

Source group: `group-004606-337fe5ce5f47`
Grouped report: `Docs/researches/groups/group-004606-337fe5ce5f47_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/ld_abs.c`
Purpose: verifier/runtime coverage for classic packet-access instructions `LD_ABS` and `LD_IND`, including calling-convention clobbers, invalid widths, skb helper interactions, reduced real-world packet parsing, arithmetic composition, VLAN paths, and generated programs via `fill_helper`. Important symbols are `BPF_LD_ABS`, `BPF_LD_IND`, helper calls like `BPF_FUNC_skb_vlan_push`, inline packet `.data`, and generator hooks such as `bpf_fill_ld_abs_vlan_push_pop`. Integration role: bridges classic BPF packet-load semantics into eBPF verifier expectations. Risks/study notes: several tests depend on implicit register side effects of classic load instructions and on architecture/driver packet access behavior.
