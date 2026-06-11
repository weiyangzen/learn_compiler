# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c

Source group: `group-001354-e87ad5337840`
Grouped report: `Docs/researches/groups/group-001354-e87ad5337840_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c`
- Purpose: NBIO v4.3 backend for newer SOC15 hardware, largely mirroring later NBIF layout with register-based doorbell port programming and optional RAS support.
- Important symbols: `nbio_v4_3_funcs`, `nbio_v4_3_sriov_funcs`, `nbio_v4_3_hdp_flush_reg`, `nbio_v4_3_ras`; SR-IOV doorbell helpers are present but intentionally empty; RAS err-event ATHUB IRQ setup is implemented.
- Dependencies/integration: depends on generated offset/mask headers, KFD remap constants, `irqsrcs_nbif_7_4.h`, PCIe capability code under `CONFIG_PCIEASPM`, and generic IRQ/RAS registration helpers.
- Risks/study notes: SR-IOV function table wires several no-op doorbell functions, so virtualization behavior must be supplied elsewhere; medium-grain light sleep has a “TODO”; RAS register-field naming is slightly inconsistent (`BIF_DOORBELL_INT_CNTL` vs `BIF_BX0_BIF_DOORBELL_INT_CNTL`) and worth extra scrutiny.
