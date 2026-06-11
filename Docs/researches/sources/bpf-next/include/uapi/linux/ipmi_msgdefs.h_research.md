# Research: sources/bpf-next/include/uapi/linux/ipmi_msgdefs.h

Source group: `group-003873-c35de0fbba2e`
Grouped report: `Docs/researches/groups/group-003873-c35de0fbba2e_research.md`

## `sources/bpf-next/include/uapi/linux/ipmi_msgdefs.h`
Purpose: shared constants for IPMI net functions, commands, completion codes, and channel/media types. Important symbols: `IPMI_NETFN_*`, common commands like `IPMI_GET_DEVICE_ID_CMD`, error/completion codes, `IPMI_MAX_MSG_LENGTH`, and `IPMI_CHANNEL_PROTOCOL_*` / `MEDIUM_*`. Dependencies/integration: included by `ipmi.h` and other IPMI stack layers to keep command numbers consistent. Risks/study notes: this file is pure numeric protocol definition; study it alongside actual command producers/consumers rather than in isolation.
