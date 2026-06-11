# Research: sources/bpf-next/net/netfilter/nf_conntrack_ftp.c

Source group: `group-004107-542d3fa1039b`
Grouped report: `Docs/researches/groups/group-004107-542d3fa1039b_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_ftp.c`
- Purpose: FTP conntrack helper that parses control-channel commands/replies (`PORT`, `EPRT`, `PASV`, `EPSV`) and installs related TCP expectations, with NAT-aware payload rewriting hooks.
- Important symbols/configuration: tunables are `ports[]` and `loose`; helper table `ftp[]` is instantiated for IPv4 and IPv6 across configured ports; parser helpers include `try_rfc959`, `try_rfc1123`, `try_eprt`, `try_epsv_response`, `find_pattern`; sequencing support uses `nf_ct_ftp_master` state and remembered newline-adjacent TCP sequence numbers.
- Dependencies/integration/risk/study notes: depends on TCP payload linearization, conntrack helper/expect APIs, sequence-adjust/NAT interplay via `nf_nat_ftp_hook`, and helper extension state. Risks are parser sensitivity to partial commands, global spinlock contention (`nf_ftp_lock`), acceptance of mismatched addresses only in `loose` mode, and failover-specific sequence pickup behavior from netlink restore path. Study parser matching, then expectation creation, then NAT hook delegation.
