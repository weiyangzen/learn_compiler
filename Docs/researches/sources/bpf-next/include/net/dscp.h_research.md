# Research: sources/bpf-next/include/net/dscp.h

Source group: `group-003832-b879958b53c8`
Grouped report: `Docs/researches/groups/group-003832-b879958b53c8_research.md`

## `sources/bpf-next/include/net/dscp.h`
Purpose: symbolic DSCP codepoint definitions plus documentation of the IANA pool layout. Important symbols: `DSCP_CS*`, `DSCP_AF*`, `DSCP_EF`, `DSCP_VOICE_ADMIT`, `DSCP_LE`, `DSCP_MAX`. Dependencies/integration: intended for QoS/traffic-marking code that wants readable constants instead of raw DSCP values. Risks/study notes: this is a constant registry, not a parser or policy layer; `DSCP_MAX` is the size of the 6-bit namespace, not the largest assigned codepoint value.
