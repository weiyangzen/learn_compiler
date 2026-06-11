# Research: sources/bpf-next/include/linux/seg6_genl.h

Source group: `group-003810-a567e623297f`
Grouped report: `Docs/researches/groups/group-003810-a567e623297f_research.md`

## `sources/bpf-next/include/linux/seg6_genl.h`
- Purpose: wrapper for SRv6 generic-netlink UAPI definitions.
- Important symbols/configuration: only includes `<uapi/linux/seg6_genl.h>`.
- Dependencies/integration/risk/study notes: integration is naming/visibility only; no private helpers or state. Risks are entirely in the UAPI schema, not this header.
