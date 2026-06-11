# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-misc-v3.h

Source group: `group-002982-df0ece8edb45`
Grouped report: `Docs/researches/groups/group-002982-df0ece8edb45_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-misc-v3.h`
Purpose: v3 PCS_MISC offset definitions.

Important symbols/configuration:
- Includes `CLAMP_ENABLE`, oscillator detect config fields, and `PCIE_INT_AUX_CLK_CONFIG1`.

Dependencies/integration role:
- Used by the PCIe driver’s v3 PCS_MISC init tables such as `sdm845_qmp_pcie_pcs_misc_tbl`.

Risks:
- Offsets are protocol-adjacent despite living in a “misc” block; semantic grouping is loose.

Study notes:
- `OSC_DTCT_*` and `INT_AUX_CLK_CONFIG1` recur across later generations with shifted offsets.
