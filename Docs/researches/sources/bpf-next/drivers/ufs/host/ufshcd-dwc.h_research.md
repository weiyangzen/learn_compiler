# Research: sources/bpf-next/drivers/ufs/host/ufshcd-dwc.h

Source group: `group-003396-2dd4c98e5936`
Grouped report: `Docs/researches/groups/group-003396-2dd4c98e5936_research.md`

## `sources/bpf-next/drivers/ufs/host/ufshcd-dwc.h`
- Purpose: header for DesignWare helper code, defining RMMI/M-PHY attribute IDs, register offsets, FSM enums, and the attribute-value helper struct.
- Important symbols/config: `struct ufshcd_dme_attr_val`, `ufshcd_dwc_link_startup_notify()`, `ufshcd_dwc_dme_set_attrs()`, plus M-PHY register macros like `RX_OVRD_IN_1(n)` and `FW_CALIB_CCFG(n)`.
- Dependencies: UFS core headers and DWC hardware conventions.
- Integration role: shared API/constant layer for DWC-based platform drivers.
- Risks: mostly constant definitions; correctness depends entirely on matching the Synopsys register map.
- Study notes: pair with `ufshci-dwc.h`; this header is about MIB/register semantics, the other about HCI register offsets.
