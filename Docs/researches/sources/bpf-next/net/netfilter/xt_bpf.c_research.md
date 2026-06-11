# Research: sources/bpf-next/net/netfilter/xt_bpf.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/xt_bpf.c`
- Purpose: `bpf` match executing classic socket-filter BPF programs against packets.
- Key symbols: bytecode/fd/path validation helpers, revision-0 `xt_bpf_info`, revision-1 mode-aware `xt_bpf_info_v1`, `bpf_mt[_v1]()`.
- Dependencies: BPF program loaders `bpf_prog_create`, `bpf_prog_get_type`, `bpf_prog_get_type_path`, program execution helpers.
- Integration role: family-unspecified match that embeds or references BPF filters from xtables rules.
- Risks/study notes: only `BPF_PROG_TYPE_SOCKET_FILTER` is accepted; revision 1 changes execution helper to `bpf_prog_run_save_cb`, preserving skb cb handling.
