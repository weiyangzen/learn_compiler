# Research: sources/bpf-next/drivers/ata/pata_mpiix.c

Source group: `group-001047-30b1b86f58f1`
Grouped report: `Docs/researches/groups/group-001047-30b1b86f58f1_research.md`

## `sources/bpf-next/drivers/ata/pata_mpiix.c`
Driver for Intel MPIIX, a bridge-era controller whose ATA timing is PCI-configured but whose IDE ports live at legacy ISA addresses rather than PCI BARs.

- Important symbols: `IDETIM` register bits (`IORDY`, `PPE`, `FTIM`, `ENABLED`, `SECONDARY`) control both channel enable and current timing bank; `mpiix_set_piomode()` writes PIO timing plus flags into `0x6C`.
- Runtime model: because only one device timing can be active at a time, `mpiix_qc_issue()` lazily reprograms timings for the device about to receive a command and stores the currently loaded device pointer in `ap->private_data`.
- Probe/init: `mpiix_init_one()` checks `ENABLED`, chooses primary or secondary legacy port/IRQ from `SECONDARY`, maps fixed I/O ports, and activates a PIO-only libata host.
- Integration role: custom probe avoids generic PCI IDE setup because disabling the bridge would affect unrelated functions and the device does not present conventional IDE BARs.
- Risks/study notes: this is timing-bank switching hardware, not independent per-device timings; ThinkPad/PCMCIA caveat in the header notes cases where the secondary address is decoded elsewhere and must not be claimed here.
