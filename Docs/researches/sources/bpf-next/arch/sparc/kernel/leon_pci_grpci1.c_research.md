# Research: sources/bpf-next/arch/sparc/kernel/leon_pci_grpci1.c

Source group: `group-000889-2b494475b17c`
Grouped report: `Docs/researches/groups/group-000889-2b494475b17c_research.md`

## `sources/bpf-next/arch/sparc/kernel/leon_pci_grpci1.c`
Purpose: GRPCI1 host bridge driver for LEON, covering config-space access, window setup, virtual IRQ fanout, error IRQ handling, and OF probing. Important symbols are `struct grpci1_priv`, `grpci1_cfg_{r,w}{8,16,32}()`, `grpci1_pci_flow_irq()`, `grpci1_hw_init()`, and `grpci1_of_probe()`. Dependencies include LEON IRQ plumbing (`leon_update_virq_handling()`), platform resources, endian-swapped MMIO register access, PCI core callbacks via `grpci1_ops`, and DT properties such as `all_pci_errors`. Integration role: programs GRPCI1’s BAR/window model, maps PCI INTA-D into virtual IRQs, and then delegates enumeration to `leon_pci_init()`. Risks/study notes: single global `grpci1priv` means only one controller is supported; config access depends on manual bus select and CTO/master-abort clearing, and the bridge assumes little-endian PCI byte twisting support.
