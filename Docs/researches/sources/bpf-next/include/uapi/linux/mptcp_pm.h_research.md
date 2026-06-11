# Research: sources/bpf-next/include/uapi/linux/mptcp_pm.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/mptcp_pm.h`
- Purpose: Auto-generated generic-netlink schema header for MPTCP path-manager commands, events, and nested attributes.
- Important symbols/deps: Defines family name/version plus enums for events (`mptcp_event_type`), PM commands, top-level attrs, endpoint attrs, subflow attrs, and event attrs.
- Integration/risk/study notes: Since it is generated from YAML, enum stability is part of the YNL contract; gaps in enum numbering are intentional and reflect historical ABI; study this as a netlink schema, not as executable logic.
