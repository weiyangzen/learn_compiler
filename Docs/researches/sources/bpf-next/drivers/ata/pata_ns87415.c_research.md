# Research: sources/bpf-next/drivers/ata/pata_ns87415.c

Source group: `group-001047-30b1b86f58f1`
Grouped report: `Docs/researches/groups/group-001047-30b1b86f58f1_research.md`

## `sources/bpf-next/drivers/ata/pata_ns87415.c`
Driver for NS87415 and PARISC SuperIO 87560, exposing MWDMA-only behavior with manual PIO/DMA timing flips and several errata workarounds.

- Important symbols: `ns87415_set_mode()` computes a paired read/write timing byte in registers `0x44 + 2*unit`, then toggles an IORDY/DMA enable bit in config `0x42`; `ns87415_bmdma_setup()` works around a chip bug by stuffing interrupt/error bits into the DMA command write.
- DMA path: `ns87415_bmdma_start()` switches controller timing into DMA mode immediately before starting transfer; `ns87415_bmdma_stop()` restores PIO timing afterward; `ns87415_irq_clear()` clears buggy status bits through command-register writes.
- SuperIO support: under `CONFIG_SUPERIO`, `ns87560_*` wrappers retry buggy MMIO reads and override status/taskfile/BMDMA status hooks specifically for PA-RISC’s 87560 variant.
- Integration role: `ns87415_fixup()` seeds 512-byte sector and 8-bit timing registers, and probe chooses standard or SuperIO ops before `ata_pci_bmdma_init_one()`.
- Risks/study notes: ATAPI DMA is entirely disabled; comments mention more TODO work around lazy switching and 8-bit shared timing; controller behavior depends on firmware having left it in a valid mode.
