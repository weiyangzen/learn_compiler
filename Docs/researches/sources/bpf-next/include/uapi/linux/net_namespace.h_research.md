# Research: sources/bpf-next/include/uapi/linux/net_namespace.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/net_namespace.h`
- Purpose: Attribute IDs for `RTM_NEWNSID`/`RTM_GETNSID` network-namespace identification messages.
- Important symbols/deps: `NETNSA_*` attrs and sentinel `NETNSA_NSID_NOT_ASSIGNED`.
- Integration/risk/study notes: Minimal netlink schema header; main study point is distinguishing current/target namespace IDs and pid/fd-based lookup inputs.
