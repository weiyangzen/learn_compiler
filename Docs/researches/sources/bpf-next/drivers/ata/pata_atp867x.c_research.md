# Research: sources/bpf-next/drivers/ata/pata_atp867x.c

Source group: `group-001046-fd23f97d7a22`
Grouped report: `Docs/researches/groups/group-001046-fd23f97d7a22_research.md`

## `sources/bpf-next/drivers/ata/pata_atp867x.c`
- Purpose/integration: MMIO-based libata PCI driver for Artop/Acard ATP867x four-channel UDMA133 controllers, building a custom `ata_host` rather than using generic PCI init helpers.
- Key symbols/config: `struct atp867x_priv` caches per-port MMIO addresses for DMA/PIO speed registers and a `pci66mhz` flag; `atp867x_set_piomode()/set_dmamode()` write those MMIO timing registers directly; `atp867x_ata_pci_sff_init_host()` maps BAR0, assigns all four ports, and calls `atp867x_fixup()` to initialize latency, port speed, preread, burst, and UDMA5 safety bits.
- Risks/study notes: master/slave DMA timing is encoded in shared bytes, so per-port private register pointers matter; cable detect is mostly “unknown” except for subsystem overrides; the host only maps BAR0 and ignores ROM BAR explicitly.
