# Research: sources/bpf-next/drivers/pci/controller/pcie-xilinx-cpm.c

Source group: `group-002952-23ac3cb66154`
Grouped report: `Docs/researches/groups/group-002952-23ac3cb66154_research.md`

## `sources/bpf-next/drivers/pci/controller/pcie-xilinx-cpm.c`
- Purpose: Xilinx Versal CPM/CPM5 PCIe host driver using generic ECAM config space, CPM-specific interrupt routing, legacy INTx and event IRQ domains, and minor link/bridge enable initialization.
- Important symbols/configuration: `struct xilinx_cpm_variant` captures CPM generation differences (`ir_status`, `ir_enable`, `ir_misc_value`, version enum). `struct xilinx_cpm_pcie` stores both bridge CSR base and CPM SLCR base, two IRQ domains, ECAM window, and shared register lock. IRQ handling is split into legacy INTx (`IDRN/IDRN_MASK`) and RC event interrupts (`IDR/IMR` plus optional SLCR local status).
- Dependencies: PCI ECAM core (`pci_ecam_create`, `pci_generic_ecam_ops`), irqdomain/chained IRQ infrastructure, DT-named resources `cfg`, `cpm_slcr`, and optionally `cpm_csr`.
- Integration role: Probe allocates a host bridge, optionally sets up IRQ domains depending on variant, maps ECAM/config resources, initializes bridge interrupt state, wires chained handlers, and then hands generic ECAM ops to `pci_host_probe()`.
- Risks: Host bridge `sysdata` is the ECAM window (`port->cfg`), not the controller struct, because config accesses are entirely generic; controller-private state only matters for interrupts. CPM5NC host skips all IRQ-domain setup and some init, so support is intentionally asymmetric. Event IRQ handler clears registers in both bridge and CPM SLCR spaces; ordering bugs there would be hard to diagnose.
- Study notes: This driver is much thinner than the MediaTek/Renesas/Rockchip ones because enumeration uses standard ECAM; the interesting part is variant-specific interrupt plumbing rather than config or ATU programming.
