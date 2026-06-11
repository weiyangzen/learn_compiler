# Research: sources/bpf-next/drivers/bcma/driver_pcie2.c

Source group: `group-001059-fbe6b016ecc4`
Grouped report: `Docs/researches/groups/group-001059-fbe6b016ecc4_research.md`

## `sources/bpf-next/drivers/bcma/driver_pcie2.c`
Purpose: init/runtime support for newer BCMA PCIe Gen2 cores.

Important symbols/configuration: `bcma_core_pcie2_cfg_write` is the indirect config writer; init is centered in `bcma_core_pcie2_init`; revision/chip workarounds include `bcma_core_pcie2_war_delay_perst_enab`, `bcma_core_pcie2_hw_ltr_war`, `pciedev_crwlpciegen2*`, and `pciedev_reg_pm_clk_period`. Runtime `bcma_core_pcie2_up` sets PCIe MRRS via `pcie_set_readrq`.

Dependencies/integration: depends on `pcie2_read32/write32/set32`, PMU clock query `bcma_pmu_get_alp_clock`, host PCI device `bus->host_pci`, and chip/revision constants. `main.c` initializes this when `BCMA_CORE_PCIE2` unit 0 exists; `host_pci.c` calls `bcma_core_pcie2_up` on resume/up.

Risks: several TODO/disabled workaround blocks mean the implementation is incomplete by design; register programming uses hard-coded offsets/values; behavior is heavily gated by chip IDs and narrow revision ranges.

Study notes: this file is mostly workaround programming, not generic PCIe enumeration. `reqsize` selection is the main persistent runtime state.
