# Research: sources/bpf-next/include/linux/netfilter/nf_conntrack_ftp.h

Source group: `group-003791-d4683f621208`
Grouped report: `Docs/researches/groups/group-003791-d4683f621208_research.md`

## `sources/bpf-next/include/linux/netfilter/nf_conntrack_ftp.h`
FTP conntrack helper/NAT coordination header.

- Important symbols: `FTP_PORT`, `NF_CT_FTP_SEQ_PICKUP`, `NUM_SEQ_TO_REMEMBER`, `struct nf_ct_ftp_master`, `nf_nat_ftp_hook_fn`, `nf_nat_ftp_hook`.
- Dependencies: netfilter core, skb, types, conntrack expectations, and uapi FTP helper definitions.
- Integration role: `nf_ct_ftp_master` stores per-master-connection sequence-tracking state used by the helper; NAT, if loaded, attaches through the exported RCU hook pointer.
- Risks: protocol parsing is sequence-sensitive; the helper tracks newline-relative sequence positions in both directions. Wrong state maintenance would break expectation creation or NAT rewriting for active/passive FTP.
- Study notes: the header shows the state model clearly: a small master-side structure plus a NAT callback interface.
