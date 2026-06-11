# Research: sources/bpf-next/drivers/pci/pwrctrl/generic.c

Source group: `group-002962-5ecf038d877d`
Grouped report: `Docs/researches/groups/group-002962-5ecf038d877d_research.md`

## `sources/bpf-next/drivers/pci/pwrctrl/generic.c`
- Purpose: generic PCI power-control platform driver for simple PCI slots/endpoints powered either by regulators/optional clock or by a `pwrseq` provider.
- Important symbols: `struct slot_pwrctrl` wraps `struct pci_pwrctrl`; `slot_pwrctrl_power_on()` and `_power_off()` choose between `pwrseq` operations and regulator/clock sequencing; `slot_pwrctrl_probe()` discovers resources, initializes the core wrapper, and registers readiness with `devm_pci_pwrctrl_device_set_ready()`.
- Configuration and policy: OF match table includes a generic bridge class node (`"pciclass,0604"`) and a specific Renesas xHCI endpoint (`"pci1912,0014"`). If an OF graph is present, the driver prefers `devm_pwrseq_get(dev, "pcie")`; otherwise it gathers all regulators from the node and an optional unnamed clock.
- Dependencies: power sequencing consumer API, regulator bulk API, clocks, platform driver core, OF graph presence test, and the pwrctrl core framework.
- Integration role: default implementation for nodes that only need straightforward power toggling before PCI enumeration.
- Risks: when using regulators, `clk_prepare_enable()` failure occurs after supplies are enabled and there is no rollback in `slot_pwrctrl_power_on()`. The managed cleanup action frees regulator metadata, not power state; correctness relies on the framework/device lifecycle to power off separately.
- Study notes: this driver shows the minimal contract a pwrctrl provider must satisfy: fill `power_on`/`power_off`, call `pci_pwrctrl_init()`, then mark the device ready.
