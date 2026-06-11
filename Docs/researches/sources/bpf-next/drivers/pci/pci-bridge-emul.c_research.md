# Research: sources/bpf-next/drivers/pci/pci-bridge-emul.c

Source group: `group-002959-2c8b6a13e351`
Grouped report: `Docs/researches/groups/group-002959-2c8b6a13e351_research.md`

## `sources/bpf-next/drivers/pci/pci-bridge-emul.c`
- Purpose: software emulation of a PCI-to-PCI bridge config space, optionally with PCIe capability space, for controllers whose hardware lacks a real root port function.
- Important symbols: register-behavior tables `pci_regs_behavior[]` and `pcie_cap_regs_behavior[]`; `pci_bridge_emul_init()`/`pci_bridge_emul_cleanup()`; config access entry points `pci_bridge_emul_conf_read()` and `pci_bridge_emul_conf_write()`; local SSVID capability handler `pci_bridge_emul_read_ssid()`.
- Dependencies/config: uses the public interface from `pci-bridge-emul.h`; callers supply `struct pci_bridge_emul_ops` callbacks to override base, PCIe, or extended-capability behavior.
- Integration role: provides default in-memory config-space semantics while allowing controller drivers to intercept selected registers; enforces PCI/PCIe-style RO/RW/W1C behavior and capability chaining.
- Risks/study notes: reserved bits are forcibly read as zero, which is correct architecturally but can hide caller mistakes; W1C handling in writes is subtle and split between stored state and callback-visible state; capability placement auto-selection assumes caller-provided offsets do not conflict; comment mentions `pci_sw_bridge_ops` while the actual exported type is `pci_bridge_emul_ops`, which looks like stale commentary.
