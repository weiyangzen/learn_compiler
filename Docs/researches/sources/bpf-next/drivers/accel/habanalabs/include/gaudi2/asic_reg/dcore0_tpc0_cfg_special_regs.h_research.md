# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_cfg_special_regs.h

Source group: `group-001003-e0c6bf3b359a`
Grouped report: `Docs/researches/groups/group-001003-e0c6bf3b359a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_cfg_special_regs.h`
- Purpose: generic “special regs” aperture for the TPC config domain, mainly private, spare, security, and ECC-related control/status.
- Important symbols: `GLBL_PRIV_0..31`, `MEM_GW_*`, `MEM_ECC_*`, `GLBL_ERR_*`, `GLBL_SPARE_*`, and `GLBL_SEC_0..31`.
- Dependencies/integration: likely used by bring-up, debug, RAS, and privileged firmware/driver paths rather than normal dispatch programming.
- Risks/study notes: register names are generic and hardware-specific, so misuse is easy; ECC/error-mask registers usually have sticky/clear semantics not visible here.
