# Research: sources/bpf-next/drivers/remoteproc/qcom_common.h

Source group: `group-003135-d6bf4b6426bd`
Grouped report: `Docs/researches/groups/group-003135-d6bf4b6426bd_research.md`

## `sources/bpf-next/drivers/remoteproc/qcom_common.h`
- Purpose: public helper declarations and subdevice wrapper structs for Qualcomm remoteproc implementations.
- Important symbols/config: wrapper structs `qcom_rproc_glink`, `qcom_rproc_subdev`, `qcom_rproc_ssr`, `qcom_rproc_pdm`; function declarations for minidump, dump-segment registration, GLINK/SMD/SSR/PDM helpers, and optionally sysmon integration.
- Dependencies/integration: intended for Qualcomm remoteproc drivers to compose common transports/notifications without reimplementing `rproc_subdev` plumbing.
- Risks/study notes: conditional `CONFIG_QCOM_SYSMON` stubs mean callers must tolerate NULL/no-op sysmon behavior.
