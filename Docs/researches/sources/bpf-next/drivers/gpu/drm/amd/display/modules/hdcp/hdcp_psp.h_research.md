# Research: sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/hdcp_psp.h

Source group: `group-001451-d5a37d44cf3b`
Grouped report: `Docs/researches/groups/group-001451-d5a37d44cf3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/hdcp_psp.h`
- Purpose: defines the firmware-facing ABI for PSP DTM and HDCP trusted applications.
- Important symbols/config: command enums `ta_dtm_command`, `ta_hdcp_command`; message IDs/sizes `ta_hdcp2_msg_id`, `ta_hdcp2_hdcp2_msg_id_max_size`; shared-memory layouts `ta_dtm_shared_memory`, `ta_hdcp_shared_memory`; size constants like `PSP_HDCP_SRM_FIRST_GEN_MAX_SIZE`.
- Dependencies: includes PSP/amdgpu types (`psp_context`, `amdgpu_firmware_info`, `psp_gfx_cmd_resp`) and is consumed directly by `hdcp_psp.c`.
- Integration role: acts as the contract between kernel-side driver code and secure firmware; all prepare/process messages and topology updates are serialized through these structs.
- Risks/study notes: this is ABI-sensitive code, not ordinary internal API; field ordering, enum values, and max-size constants must stay aligned with firmware expectations.
