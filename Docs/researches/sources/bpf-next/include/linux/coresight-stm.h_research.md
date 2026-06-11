# Research: sources/bpf-next/include/linux/coresight-stm.h

Source group: `group-003750-ec59db889528`
Grouped report: `Docs/researches/groups/group-003750-ec59db889528_research.md`

## `sources/bpf-next/include/linux/coresight-stm.h`
Purpose: trivial wrapper exposing UAPI CoreSight STM definitions to kernel users.

- Important symbols: only includes `<uapi/linux/coresight-stm.h>`.
- Dependencies: UAPI STM header.
- Integration role: kernel code includes a Linux-path header instead of the raw UAPI path.
- Risks: none visible here.
- Study notes: purely a pass-through include.
