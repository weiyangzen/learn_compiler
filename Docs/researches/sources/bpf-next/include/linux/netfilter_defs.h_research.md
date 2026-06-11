# Research: sources/bpf-next/include/linux/netfilter_defs.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/netfilter_defs.h`
- Purpose: tiny shared core constants for netfilter hook counts.
- Key symbols: `NF_ARP_NUMHOOKS`, `NF_MAX_HOOKS`.
- Dependencies/integration: aliases `NF_MAX_HOOKS` to IPv4/INET hook count from uapi.
- Risks/study notes: minimal wrapper; hook-count assumptions elsewhere derive from these values.
