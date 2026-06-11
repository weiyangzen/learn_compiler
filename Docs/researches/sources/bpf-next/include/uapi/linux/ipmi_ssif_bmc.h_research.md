# Research: sources/bpf-next/include/uapi/linux/ipmi_ssif_bmc.h

Source group: `group-003873-c35de0fbba2e`
Grouped report: `Docs/researches/groups/group-003873-c35de0fbba2e_research.md`

## `sources/bpf-next/include/uapi/linux/ipmi_ssif_bmc.h`
Purpose: SSIF BMC message container ABI. Important symbols: `IPMI_SSIF_PAYLOAD_MAX` and `struct ipmi_ssif_msg { len, payload[] }`. Dependencies/integration: only `<linux/types.h>`; intended for SMBus/SSIF BMC-facing userspace or driver interfaces. Risks/study notes: max length includes netfn/cmd, so buffer sizing and validation must match SSIF framing expectations exactly.
