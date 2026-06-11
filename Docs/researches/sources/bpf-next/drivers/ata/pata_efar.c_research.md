# Research: sources/bpf-next/drivers/ata/pata_efar.c

Source group: `group-001046-fd23f97d7a22`
Grouped report: `Docs/researches/groups/group-001046-fd23f97d7a22_research.md`

## `sources/bpf-next/drivers/ata/pata_efar.c`
- Purpose/integration: Libata PCI driver for an EFAR PIIX4-like controller with widened UDMA fields and UDMA66 support, using standard BMDMA init with parallel scan.
- Key symbols/config: `efar_pre_reset()` checks per-port enable bits in config bytes `0x41/0x43`; `efar_set_piomode()` and `efar_set_dmamode()` are PIIX-style timing encoders protected by `efar_lock`, with separate handling for master/slave timing registers and UDMA enable bits; `efar_cable_detect()` reads config byte `0x47`.
- Risks/study notes: comments emphasize similarity to Intel PIIX but not full identity, so register semantics come from clone behavior; ATAPI devices inherit the generic libata flow and there are no explicit ATAPI quirks here.
