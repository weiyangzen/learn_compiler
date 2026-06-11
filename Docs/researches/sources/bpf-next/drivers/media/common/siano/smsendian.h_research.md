# Research: sources/bpf-next/drivers/media/common/siano/smsendian.h

Source group: `group-002102-1a89837a35bf`
Grouped report: `Docs/researches/groups/group-002102-1a89837a35bf_research.md`

## `sources/bpf-next/drivers/media/common/siano/smsendian.h`
- Small public header for the endian helpers, exposing the three conversion entry points used by Siano transport code.
- Its role is purely declarative, but it matters because the conversion boundary is externalized rather than hidden inside the transport path; callers must ensure they invoke header conversion before interpreting message IDs/lengths on big-endian systems.
