# Research: sources/bpf-next/drivers/ata/pata_cs5535.c

Source group: `group-001046-fd23f97d7a22`
Grouped report: `Docs/researches/groups/group-001046-fd23f97d7a22_research.md`

## `sources/bpf-next/drivers/ata/pata_cs5535.c`
- Purpose/integration: Geode CS5535 single-channel libata BMDMA driver, programming timing through model-specific registers instead of normal PCI config space.
- Key symbols/config: `cs5535_set_piomode()` writes PIO command/data timings with `wrmsr()` and preserves the PIO “format 1” flag in the DMA MSR; `cs5535_set_dmamode()` selects from fixed UDMA/MWDMA timing tables; cable detection is a single PCI config bit at `0x48`; probe always exposes only the primary port and uses `ata_dummy_port_info` for the second.
- Risks/study notes: architecture dependence is explicit via `<asm/msr.h>`; there is no chipset init path beyond generic libata setup, so correctness assumes firmware exposed the IDE function sanely; only one ATA channel is supported in this file.
