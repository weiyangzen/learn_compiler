# Research: sources/bpf-next/drivers/ata/pata_legacy.c

Source group: `group-001047-30b1b86f58f1`
Grouped report: `Docs/researches/groups/group-001047-30b1b86f58f1_research.md`

## `sources/bpf-next/drivers/ata/pata_legacy.c`
Generic legacy ISA-side ATA driver for fixed I/O port ranges on PC-class systems, with optional probing of primary/secondary and tertiary+ legacy IDE ports.

- Important symbols: module params `all`, `probe_all`, `probe_mask`, `autospeed`, `pio_mask`, `iordy_mask` steer scanning and “snooping” controller behavior; `legacy_probe_add()` builds a stable probe list in canonical port order.
- Controller model: `legacy_controller` entries currently distinguish BIOS-configured controllers versus “Snooping” hardware that auto-detects speed changes; `legacy_set_mode()` intentionally leaves whatever PIO mode firmware selected.
- Probe/init: `legacy_init()` scans PCI devices to avoid collisions with native IDE resources and special bridge cases (`CS5510/5520`, `MPIIX`), then instantiates `platform_device`s for requested ISA ports and activates libata hosts on fixed legacy IRQs.
- Integration role: bridges ancient non-enumerable ATA ports into libata without any PCI driver dependency; uses async synchronization to let detection settle before deciding whether to keep the host.
- Risks/study notes: deliberately conservative and PIO-only; shared global arrays `probe_list`, `legacy_data`, `legacy_host` retain state across module lifetime; tertiary probing is intentionally disabled when PCI exists unless requested.
