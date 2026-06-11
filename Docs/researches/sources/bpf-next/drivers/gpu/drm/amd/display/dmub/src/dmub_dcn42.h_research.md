# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn42.h

Source group: `group-001449-0f7a1e675dc7`
Grouped report: `Docs/researches/groups/group-001449-0f7a1e675dc7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn42.h`
- Purpose: DCN4.2 register schema and API declaration header.
- Important symbols/configuration: combines DCN35-era registers plus DCN401 register-inbox/outbox registers and host interrupt CSR fields; exports the full set of reset, mailbox, GPINT, reg-mailbox, diagnostics, boot, and pre-OS helpers.
- Dependencies/integration/risk/study notes: defines the mutable `dmub_srv_dcn42_regs` used by runtime init with `dc_context->dcn_reg_offsets`. Study note: field list drops `CC_DC_PIPE_DIS`, consistent with `is_supported()` no longer probing a disable bit.
