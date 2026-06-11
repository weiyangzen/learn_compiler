# Research: sources/bpf-next/net/ipv6/netfilter/Makefile

Source group: `group-004080-f338598a2b4d`
Grouped report: `Docs/researches/groups/group-004080-f338598a2b4d_research.md`

## `sources/bpf-next/net/ipv6/netfilter/Makefile`
Purpose: build map for IPv6 netfilter objects.

Important symbols/configuration: `obj-*` lines map config symbols to modules/objects; `nf_defrag_ipv6-y` is a composite object; order comment notes `ip6_tables.o` must link first among legacy tables.

Dependencies: directly mirrors the Kconfig symbols.

Integration role: tells which source file implements each IPv6 netfilter feature and which pieces are grouped into a single module.

Risks: link-order note matters for registration/availability assumptions in legacy ip6tables; composite objects can hide dependencies across files.

Study notes: this is the quickest index for correlating `CONFIG_*` to implementation files in this subset.
