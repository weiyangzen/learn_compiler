# Research: sources/bpf-next/include/net/mpls_iptunnel.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/mpls_iptunnel.h`
Purpose: lightweight MPLS lwtunnel encapsulation metadata definition. Important symbols are `struct mpls_iptunnel_encap` and `mpls_lwtunnel_encap()`. Dependencies are `lwtunnel_state`; integration role is interpreting `lwtstate->data` as an MPLS label stack/TTL policy block. Risks/study notes: the payload is variable-length (`label[]`), so allocation and bounds are entirely external.
