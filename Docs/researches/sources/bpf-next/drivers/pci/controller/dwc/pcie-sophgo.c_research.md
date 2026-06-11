# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-sophgo.c

Source group: `group-002948-617acbd25530`
Grouped report: `Docs/researches/groups/group-002948-617acbd25530_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-sophgo.c`
- Purpose: Minimal Sophgo DesignWare RC driver focused on host bring-up plus custom INTx/MSI interrupt enablement.
- Important symbols/configuration: `struct sophgo_pcie` stores DWC state, APP register base, bulk clocks, and an IRQ domain for INTx. `sophgo_pcie_intx_handler()` demultiplexes controller INTx bits into Linux IRQ domain IRQs. `sophgo_pcie_disable_l0s_l1()` clears ASPM advertisement in `LNKCAP`.
- Dependencies: DWC host core, generic IRQ domain/chained IRQ APIs, bulk clock enablement, DT child `interrupt-controller` node, and APP registers `PCIE_INT_SIGNAL`/`PCIE_INT_EN`.
- Integration role: Probe maps APP registers, enables all clocks via `devm_clk_bulk_get_all_enabled()`, then calls `dw_pcie_host_init()` with a host-init callback that creates the INTx domain, chains the upstream IRQ, disables ASPM L0s/L1 advertisement, and enables controller MSI reception.
- Risks: No explicit stop/deinit path is present here; teardown relies on devm and generic DWC cleanup. INTx extraction assumes bit layout in `PCIE_INT_SIGNAL_INTX`; wrong hardware definition would misroute interrupts. Disabling ASPM by editing capability registers is a blunt compatibility workaround.
- Study notes: This is a compact example of a DWC host wrapper whose main non-generic value is interrupt plumbing rather than PHY/reset sequencing.
