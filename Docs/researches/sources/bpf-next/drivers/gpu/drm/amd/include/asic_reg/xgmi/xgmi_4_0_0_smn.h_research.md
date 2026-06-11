# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/xgmi/xgmi_4_0_0_smn.h

Source group: `group-001571-40e1fc0c4933`
Grouped report: `Docs/researches/groups/group-001571-40e1fc0c4933_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/xgmi/xgmi_4_0_0_smn.h`
Purpose: SMN address definition for the XGMI 4.0.0 PCS error-status register.

Important symbols/configuration:
- `smnXGMI0_PCS_GOPX16_PCS_ERROR_STATUS` is `0x11af0210`.

Dependencies:
- Standalone macro header.
- Intended to be used with `xgmi_4_0_0_sh_mask.h`.

Integration role:
- Connects symbolic register name to the actual SMN offset used by register read/write infrastructure.

Risks:
- No validation or aliasing support; correctness depends entirely on external code selecting the right ASIC header.
- Address differs from WAFL by block base, so mixing families would be a hard-to-spot bug.

Study notes:
- The address/header split is consistent with generated ASIC register packs.
- Comparing this to newer XGMI generations helps isolate interface stability versus register-map drift.
