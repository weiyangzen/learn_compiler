# Research: sources/bpf-next/drivers/ata/pata_cs5536.c

Source group: `group-001046-fd23f97d7a22`
Grouped report: `Docs/researches/groups/group-001046-fd23f97d7a22_research.md`

## `sources/bpf-next/drivers/ata/pata_cs5536.c`
- Purpose/integration: CS5536 libata PCI driver with an abstraction layer that can program either virtualized PCI timing dwords or the real Geode MSRs, primarily to survive broken BIOS register emulation.
- Key symbols/config: module param `msr` forces MSR access on 32-bit x86; `cs5536_read()/write()` always use full dword accesses; `cs5536_set_piomode()` updates `DTC` and `CAST`, `cs5536_set_dmamode()` updates `ETC`, and `cs5536_cable_detect()` checks `IDE_CFG_CABLE`; a DMI quirk swaps to `no_udma_info`.
- Risks/study notes: only the primary port is ever exposed; non-x86_32 builds compile out real MSR access; timing correctness depends on the `CFG/DTC/CAST/ETC` register model rather than the libata generic PCI helpers.
