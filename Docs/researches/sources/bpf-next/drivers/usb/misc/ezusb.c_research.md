# Research: sources/bpf-next/drivers/usb/misc/ezusb.c

Source group: `group-003443-495f890b0d06`
Grouped report: `Docs/researches/groups/group-003443-495f890b0d06_research.md`

## `sources/bpf-next/drivers/usb/misc/ezusb.c`
- Purpose: shared helper library for other drivers that need to reset and download Intel HEX firmware to EZ-USB FX1 devices.
- Important symbols/config: `struct ezusb_fx_type`, built-in FX1 descriptor `ezusb_fx1`, request codes `WRITE_INT_RAM`/`WRITE_EXT_RAM`, and exported APIs `ezusb_fx1_set_reset()` and `ezusb_fx1_ihex_firmware_download()`.
- Dependencies: firmware class, Intel HEX parsing, USB vendor control writes, and exported symbol usage by other kernel drivers.
- Integration role: abstracts the standard “write external while CPU running, assert reset, write internal, release reset” sequence into a reusable helper instead of each driver reimplementing it.
- Risks: error log strings for internal/external writes appear swapped relative to the actual branch; only FX1 support is active, while FX2 code is compiled out under `#if 0`; callers must know the correct firmware image and when to invoke the helper.
- Study notes: unlike EMI26/EMI62, this helper does not handle FPGA phases or device-specific delays; it is a minimal general-purpose downloader.
