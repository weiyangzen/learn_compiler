# Research: sources/bpf-next/net/mpls/Makefile

Source group: `group-004099-9c205cb5e094`
Grouped report: `Docs/researches/groups/group-004099-9c205cb5e094_research.md`

## `sources/bpf-next/net/mpls/Makefile`
- Purpose: MPLS object composition.
- Important symbols: `obj-$(CONFIG_NET_MPLS_GSO) += mpls_gso.o`, `obj-$(CONFIG_MPLS_ROUTING) += mpls_router.o`, `mpls_router-y := af_mpls.o`, `obj-$(CONFIG_MPLS_IPTUNNEL) += mpls_iptunnel.o`.
- Dependencies: corresponding Kconfig symbols.
- Integration role: shows `af_mpls.o` is the visible routing core object grouped into `mpls_router.o`.
- Risks: none in isolation.
- Study notes: this subset only exposes build wiring, not MPLS implementation bodies.
