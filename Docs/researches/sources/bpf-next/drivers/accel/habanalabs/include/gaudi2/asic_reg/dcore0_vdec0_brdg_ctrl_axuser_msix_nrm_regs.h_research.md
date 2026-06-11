# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_vdec0_brdg_ctrl_axuser_msix_nrm_regs.h

Source group: `group-001003-e0c6bf3b359a`
Grouped report: `Docs/researches/groups/group-001003-e0c6bf3b359a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_vdec0_brdg_ctrl_axuser_msix_nrm_regs.h`
- Purpose: AXUSER register map for the VDEC bridge normal MSI-X path.
- Important symbols: the usual high-bandwidth and low-bandwidth AXUSER fields plus read/write override registers.
- Dependencies/integration: distinct client-specific programming point for normal MSI-X signaling.
- Risks/study notes: risk is mostly configuration drift across nearly identical MSI-X client blocks; address-only headers give no safeguard against mixing them up.
