# Research: sources/bpf-next/net/netfilter/xt_cgroup.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/xt_cgroup.c`
- Purpose: `cgroup` match for matching socket-associated cgroup classid or cgroup path ancestry.
- Key symbols: revisioned checkers `cgroup_mt_check_v0/v1/v2`, runtime matchers, `priv` holding resolved `struct cgroup *`.
- Dependencies: socket ownership (`skb->sk`, `sk_fullsock`, net namespace match), optional `CONFIG_CGROUP_NET_CLASSID`, cgroup path resolution APIs.
- Integration role: local-socket-oriented policy match, limited to local in/out and postrouting hooks.
- Risks/study notes: rules fail if both path and classid are specified or if neither is specified; path resolution occurs at insertion time and stores a kernel pointer requiring destroy-time `cgroup_put`.
