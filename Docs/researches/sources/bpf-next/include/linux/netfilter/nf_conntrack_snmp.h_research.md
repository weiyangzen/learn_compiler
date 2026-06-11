# Research: sources/bpf-next/include/linux/netfilter/nf_conntrack_snmp.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/netfilter/nf_conntrack_snmp.h`
- Purpose: declares SNMP NAT helper hook indirection.
- Key symbols: `nf_nat_snmp_hook_fn`, `nf_nat_snmp_hook`.
- Dependencies/integration: conntrack/SNMP helper can call an RCU-protected NAT function if a NAT module is loaded.
- Risks/study notes: only the hook contract is here; callers must handle `NULL` hook and RCU access correctly.
