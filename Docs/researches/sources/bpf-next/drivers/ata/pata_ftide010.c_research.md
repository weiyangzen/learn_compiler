# Research: sources/bpf-next/drivers/ata/pata_ftide010.c

Source group: `group-001046-fd23f97d7a22`
Grouped report: `Docs/researches/groups/group-001046-fd23f97d7a22_research.md`

## `sources/bpf-next/drivers/ata/pata_ftide010.c`
- Purpose/integration: Platform libata BMDMA driver for the Faraday FTIDE010, with optional Gemini SATA-bridge coordination when instantiated on Cortina Gemini SoCs.
- Key symbols/config: `struct ftide010` stores MMIO base, PCLK, cable types, and Gemini routing flags; `ftide010_set_piomode()` and `ftide010_set_dmamode()` program compact timing bytes and per-device 50/66 MHz UDMA clock selection; `ftide010_qc_issue()` reapplies DMA timing when switching between master/slave because `CLK_MOD` and MWDMA timing registers are shared.
- Risks/study notes: Gemini support mutates global `pata_ftide010_port_ops` at runtime and conditionally starts/stops external SATA bridges, so multi-instance behavior deserves scrutiny; cable detection is synthetic on Gemini and otherwise defaults to PATA40 rather than probing hardware.
