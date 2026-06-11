# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/pcie_aux_regs.h

Source group: `group-001010-e0392abb0b4a`
Grouped report: `Docs/researches/groups/group-001010-e0392abb0b4a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/pcie_aux_regs.h`
- Auto-generated register address map for `PCIE_AUX`, a PCIe sideband/control block rather than the main transaction wrapper.
- Important clusters: BAR start/limit programming (`BAR0`-`BAR5`), PCIe capability knobs (`MAX_RD_REQ_SIZE`, `MAX_PAYLOAD_SIZE`, `EXT_TAG_EN`, `RCB`, ordering/snoop bits), hotplug/FLR/interrupt enable registers, LTSSM/link-state status, DBI access windows, wide diagnostic status buses (`BUS_0..28`), RAS descriptor info, and PM/L23 power-management controls.
- Integration role: likely used during PCIe bring-up, enumeration-facing configuration, and link/power diagnostics; unlike mask headers, this file exposes raw offsets only. Risk is semantic misuse of control versus status registers because names are close and no access qualifiers are given. Study notes: addresses are non-contiguous but clearly grouped by subsystem, so categorize by bring-up, hotplug/FLR, diagnostics, and PM when reading client code.
