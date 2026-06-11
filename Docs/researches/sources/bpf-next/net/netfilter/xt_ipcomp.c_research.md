# Research: sources/bpf-next/net/netfilter/xt_ipcomp.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_ipcomp.c`
- Purpose: `ipcomp` match for IPsec IPComp CPI/SPI-like identifier ranges.
- Key symbols: `comp_mt()` parallels `xt_esp.c`, reading `struct ip_comp_hdr` and checking `cpi`; `comp_mt_check()` validates inversion flags.
- Dependencies/integration: protocol-locked to `IPPROTO_COMP` for IPv4 and IPv6.
- Risks/study notes: nearly identical structure to `xt_esp.c`; malformed or truncated header triggers `hotdrop`.
