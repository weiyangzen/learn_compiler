# Research: sources/bpf-next/drivers/input/touchscreen/chipone_icn8505.c

Source group: `group-002032-261fe5c0923c`
Grouped report: `Docs/researches/groups/group-002032-261fe5c0923c_research.md`

## `sources/bpf-next/drivers/input/touchscreen/chipone_icn8505.c`
- Purpose: I2C multitouch driver for ChipOne ICN8505 with mandatory firmware upload support through a separate programming-mode transport.
- Important symbols/config:
  - Normal-mode registers use 16-bit addresses; programming mode uses I2C address `0x30` and 24-bit register addresses.
  - `struct icn8505_touch_data` carries up to 10 contacts plus a softbutton field mapped to `KEY_LEFTMETA`.
  - Firmware upload logic centers on `icn8505_try_fw_upload()` and `icn8505_upload_fw()`.
- Dependencies/integration:
  - Uses raw `i2c_transfer`, ACPI subsystem IDs for firmware naming, firmware loader, CRC32, input MT slots, touchscreen property parsing, and PM.
  - Probe requires IRQ, derives firmware name `chipone/icn8505-<subsys>.fw`, uploads firmware if necessary, reads resolution from config space, sets MT axes, and registers IRQ/input.
- Runtime behavior:
  - Firmware upload enters programming mode with magic writes, streams firmware to SRAM in 32-byte chunks, verifies uploaded length and CRC from controller registers, then boots from SRAM.
  - Resume re-runs firmware upload before re-enabling IRQ.
  - IRQ handler reads one packed contact frame and reports MT slots plus an optional meta-key softbutton.
- Risks:
  - Heavy reliance on firmware availability and correctness; device usability depends on successful upload at probe and resume.
  - Programming-mode register sequence is intentionally “magic number” based from vendor code, so maintainability/debuggability is weak.
  - ACPI-derived firmware naming means deployment is platform-specific; missing per-subsystem blobs hard-fail probe.
- Study notes: this file is the clearest contrast with `icn8318.c`: same vendor family, but substantially more complex because firmware transport is part of normal bring-up.
