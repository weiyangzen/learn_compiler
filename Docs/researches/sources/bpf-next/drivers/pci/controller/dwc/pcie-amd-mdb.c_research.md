# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-amd-mdb.c

Source group: `group-002946-f2a42675778a`
Grouped report: `Docs/researches/groups/group-002946-f2a42675778a_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-amd-mdb.c`
- Purpose: AMD MDB PCIe host bridge glue driver with custom SLCR interrupt controller handling, separate event and INTx IRQ domains, and PERST# management.
- Important symbols/configuration:
  - `struct amd_mdb_pcie` embeds `struct dw_pcie`, SLCR base, IRQ domains for INTx and MDB events, optional PERST GPIO, and mapped INTx IRQ.
  - SLCR interrupt registers `AMD_MDB_TLP_IR_*_MISC` control status/mask/enable/disable for completion timeout, PME/AER-like events, and INTx assertions.
  - `intr_cause[]` names only selected event bits; those are individually mapped and requested as Linux IRQs.
- Dependencies:
  - DWC host init, IRQ domain APIs, GPIO, DT child node parsing for per-port reset GPIO fallback.
- Integration role:
  - Main event IRQ reads pending SLCR bits, dispatches them into `mdb_domain`, then clears latched status.
  - Separate INTx handler decodes asserted legacy lines from the same status register and dispatches into `intx_domain`.
  - Probe optionally finds a child `pcie*` node for reset GPIO, otherwise falls back to host-bridge GPIO.
- Risks:
  - `amd_mdb_pcie_intr_handler()` looks up irq-domain data using the Linux IRQ number passed to the handler; correctness depends on the earlier mapping/request flow remaining aligned.
  - `amd_mdb_pcie_host_ops` is empty, so all platform-specific work must happen before `dw_pcie_host_init()`.
  - Only one root port is supported by current parsing logic.
- Study notes: this driver uses IRQ domains mainly as a software demux layer over MDB SLCR event bits rather than relying on standard DWC MSI/INTx machinery.
