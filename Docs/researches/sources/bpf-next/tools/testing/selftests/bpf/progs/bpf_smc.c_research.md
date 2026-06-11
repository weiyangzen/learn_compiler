# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_smc.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_smc.c`
SMC-related hooks: counts releases and fallback switches, forces `update_socket_protocol` return to `IPPROTO_SMC` when allowed, and exports a struct_ops `linkcheck` policy object that decides whether to set SMC TCP options based on `smc_policy_ip`. Integration role is SMC handshake/policy extensibility coverage, with risk in dependence on local preserve-access-index struct mirrors.
