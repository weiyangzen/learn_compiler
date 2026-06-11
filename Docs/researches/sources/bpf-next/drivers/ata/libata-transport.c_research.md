# Research: sources/bpf-next/drivers/ata/libata-transport.c

Source group: `group-001045-d636ee36b559`
Grouped report: `Docs/researches/groups/group-001045-d636ee36b559_research.md`

## `sources/bpf-next/drivers/ata/libata-transport.c`
- Purpose: libata transport-class integration and sysfs topology exposure. It materializes ATA ports, links, and devices as transport-class devices and exports selected attributes for inspection and management.
- Important symbols/configuration: transport objects are created by `ata_tport_add()`, `ata_tlink_add()`, and internal `ata_tdev_add()`, and removed by `ata_tport_delete()`, `ata_tlink_delete()`, and `ata_tdev_delete()`. `ata_scsi_transportt` wires libata into the SCSI transport layer with `eh_strategy_handler = ata_scsi_error` and `user_scan = ata_scsi_user_scan`. Macros generate sysfs show functions for class/error/xfer names and simple fields. Attribute groups include per-port (`nr_pmp_links`, `idle_irq`, `port_no`), per-link (`hw_sata_spd_limit`, `sata_spd_limit`, `sata_spd`), and per-device (`class`, modes, `spdn_cnt`, `ering`, `id`, `gscr`, `trim`).
- Dependencies: depends on SCSI transport framework, PM runtime, libata ACPI binding helpers, error ring iteration, IDENTIFY/GSCR interpretation helpers, and transport containers/classes.
- Integration role: this file is the driver-model/sysfs face of libata. It connects runtime ATA objects to userspace-visible topology and attributes and provides the transport template that libata SCSI hosts use.
- Risks: lifetime handling is delicate. Devices are manually `device_initialize()`d, attached to transport classes, and released via custom `release` hooks; add/delete ordering matters. Attribute output directly reflects live internal state such as error history and IDENTIFY buffers, so race assumptions rely on surrounding libata object lifetime rules rather than heavy locking here.
- Study notes: read the add/delete path in order: port -> link -> device. The generated attribute helpers explain which internal fields are intended to be stable ABI-ish sysfs outputs. `ata_port_classify()` is a small but important logging wrapper around signature classification.
