# Research: sources/bpf-next/arch/sparc/kernel/leon_pci_grpci2.c

Source group: `group-000889-2b494475b17c`
Grouped report: `Docs/researches/groups/group-000889-2b494475b17c_research.md`

## `sources/bpf-next/arch/sparc/kernel/leon_pci_grpci2.c`
Purpose: GRPCI2 host bridge driver with broader bus range, configurable target BARs, multiple IRQ modes, and richer bridge control/capability handling. Important symbols are `struct grpci2_priv`, `grpci2_cfg_*()` accessors, `grpci2_pci_flow_irq()`, `grpci2_hw_init()`, and `grpci2_of_probe()`. Dependencies include global `grpci2priv` plus `grpci2_dev_lock`, LEON IRQ wiring, platform OF properties (`barcfg`, `irq_mask`, `reset`), and direct register programming of control/status/capability space. Integration role: bridge-specific setup before calling shared `leon_pci_init()`, including choosing shared versus dedicated IRQ topology and exposing error/DMA IRQs. Risks/study notes: the host-mode capability check reads oddly and deserves cross-checking if behavior is suspicious, config-space access spin-waits on `STS_CFGERRVALID`, and property parsing contains a likely typo where `irq_mask` handling writes `do_reset`.
