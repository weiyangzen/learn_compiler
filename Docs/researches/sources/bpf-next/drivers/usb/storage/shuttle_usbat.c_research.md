# Research: sources/bpf-next/drivers/usb/storage/shuttle_usbat.c

Source group: `group-003459-c3cc4b82e2c0`
Grouped report: `Docs/researches/groups/group-003459-c3cc4b82e2c0_research.md`

## `sources/bpf-next/drivers/usb/storage/shuttle_usbat.c`
- Purpose: driver for SCM/Shuttle USB-ATAPI bridge devices, covering both HP8200e ATAPI CD-RW units and USBAT-based flash readers through one vendor-command engine.
- Important symbols/config: extensive register/command definitions for USBAT control space; `usbat_info` stores detected device type plus flash capacity/sense state; core helpers issue vendor register reads/writes, user-I/O toggles, conditional block transfers, and ATA status polling; `init_usbat()` performs a long hardware bring-up sequence and then chooses `usbat_hp8200e_transport` or `usbat_flash_transport`.
- Dependencies/integration: set up as a usb-storage transport override in probe; flash path emulates SCSI over ATA sector commands and media-change sensing, while HP8200 path wraps packet commands into ATA PACKET sequences and uses `usbat_hp8200e_rw_block_test()` for large I/O.
- Risks/study notes: very timing-sensitive, with many sleeps, status polls, and undocumented magic constants; global static `transferred` is shared across devices and commands; init and transport behavior depend heavily on side effects in bridge registers, making this one of the more fragile quirk drivers in the set.
