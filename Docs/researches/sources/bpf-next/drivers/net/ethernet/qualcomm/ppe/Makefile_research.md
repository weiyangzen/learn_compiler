# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/ppe/Makefile

Source group: `group-002629-253c4859593a`
Grouped report: `Docs/researches/groups/group-002629-253c4859593a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/ppe/Makefile`
Purpose: Kbuild manifest for the Qualcomm PPE driver. It builds `qcom-ppe.o` from `ppe.o`, `ppe_config.o`, and `ppe_debugfs.o`, gated by `CONFIG_QCOM_PPE`. Integration note: no optional sub-objects are visible here, so probe/config/debugfs are the entire compiled surface in this subset.
