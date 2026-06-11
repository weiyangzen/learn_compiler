# Research: sources/bpf-next/drivers/misc/pch_phub.c

Source group: `group-002309-a42fa2687a24`
Grouped report: `Docs/researches/groups/group-002309-a42fa2687a24_research.md`

## `sources/bpf-next/drivers/misc/pch_phub.c`
- Purpose: PCI driver for Intel EG20T / ROHM/LAPIS PHUB variants, exposing MAC and option-ROM access through sysfs and programming board-specific hub registers.
- Important symbols: large register-offset/magic-value set; `struct pch_phub_reg`; ROM helpers `pch_phub_read/write_serial_rom*`; sysfs attrs `pch_mac` and `pch_firmware`; `pch_phub_probe/remove`.
- Dependencies: PCI BAR/ROM mapping APIs, DMI and OF quirks, sysfs bin/text attributes, global `pch_phub_mutex`.
- Integration role: firmware/configuration utility driver for PHUB hardware rather than a normal runtime datapath driver.
- Risks: many hard-coded register constants and board/model branches; writes to serial ROM from sysfs are privileged and error-prone. `pch_phub_bin_read/write()` perform coarse size checks (`off` and `count` individually) rather than validating `off + count`, though loop logic bounds some cases. Driver is old-style and heavily imperative, so maintenance risk is high.
- Study notes: probe’s `driver_data` cases define the real per-device behavior; ROM/MAC layout differs materially across EG20T/ML72xx/ML7831.
