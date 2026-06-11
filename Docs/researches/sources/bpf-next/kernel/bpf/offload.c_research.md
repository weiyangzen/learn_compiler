# Research: sources/bpf-next/kernel/bpf/offload.c

Source group: `group-003904-3196913388e2`
Grouped report: `Docs/researches/groups/group-003904-3196913388e2_research.md`

## `sources/bpf-next/kernel/bpf/offload.c`
- Core BPF offload and device-bound-program infrastructure: tracks offload-capable netdevices, program/map offload lifecycles, verifier hooks, translation, and info reporting.
- Key symbols: `bpf_devs_lock`, `struct bpf_offload_dev`, `struct bpf_offload_netdev`, offload registration/unregistration, `bpf_prog_dev_bound_*`, verifier/offload callbacks (`prepare`, `insn_hook`, `finalize`, `translate`), map offload ops, and matching helpers.
- Risks/study notes: lock ordering is explicit (`RTNL` must not be taken while holding `bpf_devs_lock`); unregister may migrate objects to another device owned by same offload backend or destroy them; info-fill paths cross namespace/path APIs and assume dynamic netdev lifetime handling.
