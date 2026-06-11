# Research: sources/bpf-next/net/netfilter/nf_nat_redirect.c

Source group: `group-004110-cdfc7a92dc47`
Grouped report: `Docs/researches/groups/group-004110-cdfc7a92dc47_research.md`

## `sources/bpf-next/net/netfilter/nf_nat_redirect.c`
- Purpose: implements NAT REDIRECT for IPv4 and IPv6 by choosing a local destination address and delegating to NAT core as destination NAT.
- Important symbols: `nf_nat_redirect()`, `nf_nat_redirect_ipv4()`, `nf_nat_redirect_ipv6()`, `nf_nat_redirect_ipv6_usable()`.
- Behavior: local-out redirects to loopback; prerouting redirects to an address on the ingress device, with IPv6 filtering out mapped/tentative/unscoped-unsuitable addresses.
- Dependencies: conntrack NAT setup, device address enumeration for IPv4/IPv6.
- Integration role: specialized target helper built on top of `nf_nat_setup_info()`.
- Risks: prerouting drops if no usable local address exists; IPv6 address selection depends on scope and tentative-state checks.
- Study notes: small wrapper file; most semantics come from NAT core, while this file’s main job is picking `newdst`.
