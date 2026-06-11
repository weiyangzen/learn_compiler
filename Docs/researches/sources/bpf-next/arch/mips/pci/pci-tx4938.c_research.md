# Research: sources/bpf-next/arch/mips/pci/pci-tx4938.c

Source group: `group-000796-817565307148`
Grouped report: `Docs/researches/groups/group-000796-817565307148_research.md`

## `sources/bpf-next/arch/mips/pci/pci-tx4938.c`
Purpose: TX4938 equivalent of TX4927 helpers, with extra PCI1 clock reporting and slot-to-IRQ mapping for secondary controller devices. Key symbols: `tx4938_report_pciclk()`, `tx4938_report_pci1clk()`, `tx4938_pciclk66_setup()`, `tx4938_pcic1_map_irq()`, `tx4938_setup_pcierr_irq()`. Dependencies: TX4938/TXX9 register helpers and board config bits such as `TX4938_PCFG_ETH0_SEL`. Integration role: supports board code by exposing clock diagnostics and special internal Ethernet IRQ mapping. Risks/study notes: `tx4938_pcic1_map_irq()` returns `-1`, `0`, or real IRQ depending on controller/slot state, so callers must distinguish “not mine” from “no IRQ”.
