# Research: sources/bpf-next/drivers/ata/pata_cypress.c

Source group: `group-001046-fd23f97d7a22`
Grouped report: `Docs/researches/groups/group-001046-fd23f97d7a22_research.md`

## `sources/bpf-next/drivers/ata/pata_cypress.c`
- Purpose/integration: PCI libata driver for the CY82C693/Contaq controller, optionally enabling MWDMA while keeping the register programming model very small and chipset-specific.
- Key symbols/config: `enable_dma` module param toggles whether `info.mwdma_mask` is set; `cy82c693_set_piomode()` writes address/data/8-bit timings directly to PCI config space; `cy82c693_set_dmamode()` uses “magic” indexed I/O ports `0x22/0x23` to select MWDMA mode and timeout values; only devfn 1 is accepted.
- Risks/study notes: the secondary channel is explicitly unsupported and replaced with `ata_dummy_port_info`; DMA mode programming uses undocumented low I/O ports and fixed magic constants, so portability/debuggability is poor.
