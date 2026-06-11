# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-designware-debugfs.c

Source group: `group-002946-f2a42675778a`
Grouped report: `Docs/researches/groups/group-002946-f2a42675778a_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-designware-debugfs.c`
- Purpose: shared debugfs support for DesignWare PCIe controllers, exposing LTSSM state, RAS DES debug/error-injection/event-counter controls, and PTM debugfs integration.
- Important symbols/configuration:
  - `struct dwc_pcie_rasdes_info` stores RAS DES capability offset and a mutex protecting shadowed event-counter selector registers.
  - `err_inj_list[]` and `event_list[]` are the central user-visible debugfs catalogs for supported error injection types and event counters.
  - `dw_pcie_ptm_ops` adapts generic PTM debugfs helpers to DWC capability registers and mode-specific visibility rules.
- Dependencies:
  - Requires DWC helper functions such as `dw_pcie_find_rasdes_capability()`, `dw_pcie_get_ltssm()`, PTM capability helpers, DBI accessors, and generic PTM debugfs support.
  - Linux `debugfs`, `seq_file`, mutexes, and per-file private data allocations.
- Integration role:
  - `dwc_pcie_debugfs_init()` creates a per-controller root directory `dwc_pcie_<devname>`, optional RAS DES subtrees, `ltssm_status`, and a PTM debugfs subtree.
  - RAS DES files let users select a lane, enable counters, read counter values, and arm hardware error injection directly via DBI registers.
- Risks:
  - Many controls are raw hardware programming interfaces with minimal validation beyond field ranges; misuse can intentionally corrupt link traffic.
  - Event counter access serializes through one selector register, so concurrent users depend on `reg_event_lock`.
  - If RAS DES capability is absent, initialization silently skips that subtree by design.
- Study notes: this file is tooling/support code, not link bring-up logic; it matters for observability, validation, and ABI-like debug surface rather than runtime datapath behavior.
