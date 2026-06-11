# Research: sources/bpf-next/drivers/pci/controller/pcie-brcmstb.c

Source group: `group-002951-0b7a8992c75e`
Grouped report: `Docs/researches/groups/group-002951-0b7a8992c75e_research.md`

## `sources/bpf-next/drivers/pci/controller/pcie-brcmstb.c`
- Purpose: Broadcom STB PCIe RC driver covering many SoC families, with substantial logic for reset sequencing, inbound/outbound window programming, MSI, power management, SSC/clkreq tuning, and optional error reporting.
- Important symbols: `struct pcie_cfg_data` is the central SoC capability table (offsets, quirks, reset hooks, post-setup, inbound window count, error-report support). `struct brcm_pcie` is the RC instance. `struct brcm_msi` owns the internal MSI controller state.
- Mapping logic: `brcm_pcie_get_inbound_wins()` derives inbound BAR windows from `dma-ranges` and optional `brcm,scb-sizes`; `set_inbound_win_registers()` programs BAR/UBUS remaps; `brcm_pcie_set_outbound_win()` maps host windows downstream. The code is strict about power-of-two size/alignment rules.
- Bring-up: `brcm_pcie_setup()` resets the bridge, configures SerDes/MISC control, programs inbound/outbound windows, fixes class code, optionally limits lanes, disables L0s if requested, chooses MSI target address, and runs any SoC `post_setup()`. `brcm_pcie_start_link()` then deasserts PERST#, optionally forces max generation, configures clkreq mode, optionally enables SSC via MDIO, and reports final link speed/width.
- MSI: `brcm_pcie_enable_msi()` selects legacy 8-vector vs modern 32-vector layout based on hardware revision, creates a parent MSI domain, installs a chained IRQ handler, and programs MSI BAR/data registers.
- PM and lifecycle: add/remove bus callbacks optionally power downstream regulators; suspend/resume enter L23, assert PERST#, stop PHY, rearm/reset RESCAL, and restore regulators/MSI; remove tears down root bus, notifiers, link, PHY, and clocking.
- Error reporting: for SoCs with `has_err_report`, die/panic notifiers call `brcm_pcie_dump_err()` to decode outbound config/memory access fault registers while holding `bridge_lock`.
- Risks/study notes: this file’s behavior is highly DT- and SoC-table-dependent, so reading `pcie_cfg_data` first is the fastest way to orient. `pcie->sr` stores one downstream regulator bundle on the host object, which is enough for the visible add/remove path but is easy to over-assume as per-device state. Legacy MSI placement and inbound window sizing are tightly coupled to address map constraints.
