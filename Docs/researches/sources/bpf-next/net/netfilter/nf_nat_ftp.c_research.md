# Research: sources/bpf-next/net/netfilter/nf_nat_ftp.c

Source group: `group-004110-cdfc7a92dc47`
Grouped report: `Docs/researches/groups/group-004110-cdfc7a92dc47_research.md`

## `sources/bpf-next/net/netfilter/nf_nat_ftp.c`
- Purpose: NAT helper for FTP control commands/responses carrying IP/port literals.
- Important symbols: `nat_helper_ftp`, `nf_nat_ftp_fmt_cmd()`, `nf_nat_ftp()`, module init/exit with `nf_nat_ftp_hook`, deprecated `ports` module parameter warning.
- Dependencies: conntrack FTP parser/types, NAT helper APIs, TCP payload mangling, expectation handling.
- Integration role: rewrites `PORT`, `PASV`, `EPRT`, and `EPSV` payloads so related FTP data channels follow NAT state.
- Risks: formatting differs by command and address family; helper drops when no expectation port can be allocated or payload rewrite fails; singleton hook assumption via `BUG_ON`.
- Study notes: compare with IRC/Amanda helpers; FTP adds protocol-aware string formatting rather than a plain numeric substitution.
