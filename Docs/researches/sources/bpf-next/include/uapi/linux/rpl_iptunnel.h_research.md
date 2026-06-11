# Research: sources/bpf-next/include/uapi/linux/rpl_iptunnel.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/rpl_iptunnel.h`
- Purpose: netlink attribute identifiers/helpers for RPL tunnel encapsulation.
- Important symbols/config: attribute enum `RPL_IPTUNNEL_*` and `RPL_IPTUNNEL_SRH_SIZE(srh)` helper.
- Dependencies/integration: pairs with `rpl.h` headers carried inside tunnel attributes.
- Risks: `hdrlen` is in 8-octet units minus one; the macro encodes that convention and callers must not substitute raw byte lengths.
- Study notes: very small glue header; main value is the size helper.
