# Research: sources/bpf-next/net/netfilter/nf_conntrack_tftp.c

Source group: `group-004109-ed23b538b780`
Grouped report: `Docs/researches/groups/group-004109-ed23b538b780_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_tftp.c`
- Purpose: TFTP helper that creates an expected related UDP flow when it sees RRQ/WRQ control messages.
- Important symbols/config: module `ports[]`, exported `nf_nat_tftp_hook`, `tftp_help()`, expectation policy `tftp_exp_policy`, helper array `tftp[]`.
- Dependencies/integration: parses only the TFTP opcode after the UDP header, then uses expectation APIs or NAT callback setup. Registered for both IPv4 and IPv6 UDP helpers.
- Risks/study notes: only RRQ/WRQ install expectations; DATA/ACK/ERROR are logged only. Payload validation is minimal beyond opcode extraction, so semantics mostly rely on standard TFTP flow shape.
