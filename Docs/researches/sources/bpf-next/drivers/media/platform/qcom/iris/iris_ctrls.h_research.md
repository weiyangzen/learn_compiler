# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_ctrls.h

Source group: `group-002197-8ce34f610bfd`
Grouped report: `Docs/researches/groups/group-002197-8ce34f610bfd_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_ctrls.h`
- Purpose: exports control/capability initialization and all HFI property setter entry points.
- Important symbols/config: function families separate generic scalar setters from specialized codec/profile/rate-control/QP setters.
- Dependencies/integration: centered on `enum platform_inst_fw_cap_type` from platform data and `iris_inst`.
- Risks/study notes: header exposes many low-level setters directly, so call ordering is imposed by callers/platform tables rather than by this API surface.
