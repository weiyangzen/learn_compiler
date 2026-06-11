# Research: sources/bpf-next/include/linux/soc/qcom/smd-rpm.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/qcom/smd-rpm.h`
- Purpose: constants and write API for Qualcomm SMD RPM resource requests.
- Important symbols: active/sleep state IDs, many fourcc-like resource type constants, common key IDs, request struct `clk_smd_rpm_req`, and `qcom_rpm_smd_write()`.
- Dependencies/integration: clients serialize resource requests to RPM using state, resource type/id, and packed key/value payloads.
- Risks/study notes: resource IDs are opaque numeric fourccs; incorrect endianness assumptions would be fatal. The header exposes only write, not read/ack semantics.
