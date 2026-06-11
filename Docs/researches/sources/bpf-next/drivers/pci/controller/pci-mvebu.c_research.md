# Research: sources/bpf-next/drivers/pci/controller/pci-mvebu.c

Source group: `group-002950-68bdbbe347b6`
Grouped report: `Docs/researches/groups/group-002950-68bdbbe347b6_research.md`

## `sources/bpf-next/drivers/pci/controller/pci-mvebu.c`
Marvell Armada/Dove/Kirkwood PCIe host driver implementing a virtual multi-root topology on a single Linux root bus. It compensates for non-compliant root-port config space by combining direct MMIO register programming with `pci_bridge_emul` for the root bridge and raw config cycles for downstream devices.

Important symbols/configuration: `struct mvebu_pcie` owns shared apertures and per-port state; `struct mvebu_pcie_port` tracks per-controller MMIO, clocks, reset GPIO, INTx domain, MBUS windows, and emulated bridge state. Key flows are `mvebu_pcie_setup_hw()`, window management via `mvebu_pcie_{setup,add,set,del}_windows()`, bridge emulation callbacks in `mvebu_pci_bridge_emul_*`, and DT parsing/power-up in `mvebu_pcie_parse_port()` and `mvebu_pcie_probe()`.

Dependencies/integration: tightly coupled to Marvell MBUS (`mv_mbus_*`), DT PCI parsing, `pci_bridge_emul`, chained IRQ/irqdomain APIs, GPIO reset, clocks, and host bridge core (`pci_host_probe`). It exports a synthetic bus 0 containing all root ports, then routes accesses to the real per-port host bridge based on BDF and secondary/subordinate ranges.

Risks: window updates are explicitly non-atomic; old DTs lacking named `intx` IRQs degrade to shared/unmask-all INTx behavior; bridge BAR/class/header quirks mean generic config-space expectations would be wrong without emulation; suspend/resume restores only selected state then re-runs setup; skipped/failed ports remain absent rather than failing the whole controller.

Study notes: the long topology comment in `probe()` is the key design rationale. Focus on the emulated-vs-hardware split: root-port config accesses use `pci_bridge_emul`, child buses use `PCIE_CONF_ADDR/DATA`, and MBUS window programming mirrors bridge window registers.
