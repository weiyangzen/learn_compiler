# Research: sources/bpf-next/net/netfilter/nf_nat_irc.c

Source group: `group-004110-cdfc7a92dc47`
Grouped report: `Docs/researches/groups/group-004110-cdfc7a92dc47_research.md`

## `sources/bpf-next/net/netfilter/nf_nat_irc.c`
- Purpose: NAT helper for IRC DCC payload rewriting.
- Important symbols: `nat_helper_irc`, `help()`, module init/exit with `nf_nat_irc_hook`, deprecated `ports` module parameter warning.
- Dependencies: conntrack IRC helper, TCP mangling helper, expectation APIs.
- Integration role: rewrites DCC-advertised IPv4 address and port so peer-to-peer side channels connect back through NAT correctly.
- Risks: payload format assumptions are protocol-specific and brittle; helper drops when port allocation or TCP rewrite fails; only numeric IPv4 DCC form is visible here.
- Study notes: implementation closely mirrors FTP helper structure but with IRC-specific `"<addr> <port>"` payload formatting.
