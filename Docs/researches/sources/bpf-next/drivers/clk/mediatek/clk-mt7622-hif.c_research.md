# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt7622-hif.c

Source group: `group-001108-b1ca38f2a5a4`
Grouped report: `Docs/researches/groups/group-001108-b1ca38f2a5a4_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7622-hif.c`
- Purpose: MT7622 HIF driver for SSUSB, PCIe, and SATA-related clocks plus resets.
- Important symbols/config: `ssusb_clks[]` and `pcie_clks[]` live in separate descriptors, both with the same simple reset-bank description.
- Dependencies/integration: Simple-provider driver with two compatible strings. Parents are a mix of top-generated fixed clocks (`to_u2_phy`, `p0_1mhz`) and selected buses (`axi_sel`, `hif_sel`).
- Risks: Register layouts for PCIe and SSUSB are both defined as offset `0x30`; correctness depends on each compatible mapping a different MMIO region, not a shared block.
- Study notes: Parent names reveal how topckgen fixed clocks are turned into domain-local enables for PHY/MAC paths.
