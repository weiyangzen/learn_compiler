# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_vdec0_brdg_ctrl_axuser_msix_abnrm_regs.h

Source group: `group-001003-e0c6bf3b359a`
Grouped report: `Docs/researches/groups/group-001003-e0c6bf3b359a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_vdec0_brdg_ctrl_axuser_msix_abnrm_regs.h`
- Purpose: AXUSER register map for the VDEC bridge abnormal MSI-X path.
- Important symbols: same AXUSER field set as other bridge clients, with dedicated registers for ASID, snoop/order, QoS, overrides, and LB controls.
- Dependencies/integration: supports MSI-X write traffic attributed to the abnormal interrupt channel.
- Risks/study notes: repeated schema suggests code generation or templating should be used in consumers; writing the wrong client block would mis-tag interrupts rather than main decoder traffic.
