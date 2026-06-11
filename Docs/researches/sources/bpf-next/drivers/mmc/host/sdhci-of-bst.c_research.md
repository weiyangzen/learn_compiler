# Research: sources/bpf-next/drivers/mmc/host/sdhci-of-bst.c

Source group: `group-002322-4b4f9dd39aef`
Grouped report: `Docs/researches/groups/group-002322-4b4f9dd39aef_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-of-bst.c`
- Purpose: Black Sesame C1200 SDHCI driver with custom CRM clock domain control, eMMC reset handling, platform tuning, power-side MBIU burst configuration, and reserved-memory-backed bounce buffer for 32-bit DMA limitations.
- Important symbols/configuration: `struct sdhci_bst_priv` stores CRM base; CRM helpers access secondary resource space. `sdhci_bst_enable_clk()` programs CRM timer/RX/BCLK registers and SDHCI clock bits. `sdhci_bst_execute_tuning()` sweeps `BST_TUNING_COUNT` delay-chain states via protected CRM writes and chooses the midpoint of the longest success window. Probe allocates a fixed 32 KiB coherent bounce buffer from reserved memory.
- Dependencies: SDHCI core/platform wrapper, reserved memory API, DMA coherent allocation, MMC DT parsing, Synopsys vendor-pointer register layout assumptions.
- Integration role: probe initializes host, parses MMC/OF properties, maps the CRM register bank from resource 1, allocates the reserved bounce buffer required by hardware DMA constraints, then registers the host. Remove frees reserved memory state and removes the platform host.
- Risks: `sdhci_bst_set_power()` uses `sdhci_readw()/writew()` on `MBIU_CTRL` at offset `0x510`, which looks 32-bit and outside standard SDHCI 8-bit register patterns; worth verifying access width. Clock-divider math is simplistic integer division from a fixed 200 MHz max and may not match hardware expectations for exact frequencies. Tuning logic assumes at most two success regions and never returns error if no valid window is found beyond clamping `best` to 0. The bounce buffer is fixed-size and mandatory due to silicon limits, so large or unusual DMA paths depend on generic bounce handling elsewhere.
- Study notes: this file mixes standard SDHCI state with a second CRM block. Understanding it requires tracing both planes plus the reserved-memory DMA workaround rationale in probe comments.
