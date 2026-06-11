# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn401.h

Source group: `group-001449-0f7a1e675dc7`
Grouped report: `Docs/researches/groups/group-001449-0f7a1e675dc7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn401.h`
- Purpose: DCN4.01 register schema and exported API surface.
- Important symbols/configuration: extends the DCN35-style register list with `DMCUB_INTERRUPT_STATUS`, register inbox/outbox MMIO payload registers, and `HOST_INTERRUPT_CSR` field definitions for reg-mailbox interrupts.
- Dependencies/integration/risk/study notes: this header is the formal contract for the new register command transport used by `dmub_srv_reg_cmd_execute()`. Study note: it marks the first visible split between framebuffer ring submission and pure-MMIO message submission.
