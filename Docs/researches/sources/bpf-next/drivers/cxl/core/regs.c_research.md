# Research: sources/bpf-next/drivers/cxl/core/regs.c

Source group: `group-001254-176b1ceb718d`
Grouped report: `Docs/researches/groups/group-001254-176b1ceb718d_research.md`

## `sources/bpf-next/drivers/cxl/core/regs.c`
- Purpose: shared register-block discovery and mapping for CXL component, device, PMU, and RCRB-backed capabilities.
- Important symbols/configuration: `cxl_probe_component_regs()` and `cxl_probe_device_regs()` parse capability arrays; `cxl_find_regblock*()` parse PCI DVSEC register locator entries; `cxl_setup_regs()` maps a register block temporarily and probes it; `devm_cxl_iomap_block()` performs managed reservations/mappings.
- RCRB helpers: `cxl_rcrb_to_aer()`, `cxl_dport_map_rcd_linkcap()`, `__rcrb_to_component()`, and `cxl_rcd_component_reg_phys()` support RCH/RCD topologies.
- Dependencies: PCI config/DVSEC layout, MMIO mapping helpers, CXL capability definitions from included headers, PMU types, and consumers in `port.c` / `ras*.c`.
- Integration role: this is the low-level ABI/binary-tooling layer that turns spec-defined capability layouts into `cxl_register_map` metadata used elsewhere.
- Risks: many paths trust on-device capability headers and offsets; several helpers return `CXL_RESOURCE_NONE` on malformed windows, so callers must distinguish “not present” from “probe failed”; RCRB parsing uses raw MMIO over 4K windows.
- Study notes: read in this order: DVSEC locator parsing, component/device capability probing, then RCRB special cases.
