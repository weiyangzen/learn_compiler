# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/pcie.c

Source group: `group-001983-37dc663a66a9`
Grouped report: `Docs/researches/groups/group-001983-37dc663a66a9_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/pcie.c`
- Purpose: owns PCIe bring-up, BAR mapping, link capability discovery, config save/restore across reset, PCIe capability tuning, PCI AER recovery hooks, and the device-specific Gen3 transition sequence.
- Important symbols/config: `hfi1_pcie_init()` enables the device, claims BARs, sets 64-bit then 32-bit DMA masks, and sets bus mastering; `hfi1_pcie_ddinit()` splits BAR0 into UC CSR mappings (`kregbase1`, `kregbase2`), WC PIO buffer mapping (`piobase`), and WC receive-array mapping (`rcvarray_wc`), with a strict size check against `TXE_PIO_SEND + TXE_PIO_SIZE`. Module params `pcie_caps`, `pcie_target`, `pcie_force`, `pcie_retry`, `pcie_pset`, and `pcie_ctle` directly steer tuning and Gen3 transition behavior.
- Dependencies/integration: built on Linux PCI/DMA/MMIO APIs plus driver-local CSR helpers (`read_csr`, `write_csr`, `readq`, `writeq`), reset helpers (`hfi1_init`, `hfi1_disable_after_error`), SBus/firmware flow (`acquire_chip_resource`, `load_pcie_firmware`, `sbus_request`), and ASPM control (`aspm_hw_disable_l1`). `hfi1_pci_err_handler` is the exported PCI error callback table.
- Risks: the Gen3 path is highly stateful and hardware-specific: it assumes exclusive downstream bus ownership for `trigger_sbr()`, relies on manual PCI config restoration after SBR, temporarily disables thermal polling, and retries on speed/width mismatches. Several steps are “best effort” register writes with fallback to continuing at current speed unless `return_error` is set, so failures can degrade silently rather than hard-fail probe.
- Study notes: focus on `save_pci_variables()`/`restore_pci_variables()` and `do_pcie_gen3_transition()` as the reset/retrain core. The EQ preset tables, CTLE tables, and gasket interrupt programming are effectively firmware/PHY policy embedded in C; they matter for ABI/hardware behavior even though they are not exposed as userspace interfaces.
