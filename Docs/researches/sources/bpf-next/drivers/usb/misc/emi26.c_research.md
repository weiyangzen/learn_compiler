# Research: sources/bpf-next/drivers/usb/misc/emi26.c

Source group: `group-003443-495f890b0d06`
Grouped report: `Docs/researches/groups/group-003443-495f890b0d06_research.md`

## `sources/bpf-next/drivers/usb/misc/emi26.c`
- Purpose: firmware loader for the Emagic EMI 2|6 USB audio interface before the real audio driver can bind.
- Important symbols/config: vendor/product IDs for pre-firmware devices, Anchor request codes `ANCHOR_LOAD_INTERNAL`, `ANCHOR_LOAD_EXTERNAL`, `ANCHOR_LOAD_FPGA`, `CPUCS_REG`, `FW_LOAD_SIZE`, and firmware names `emi26/loader.fw`, `emi26/bitstream.fw`, `emi26/firmware.fw`.
- Dependencies: USB control writes, Intel HEX firmware parsing via `request_ihex_firmware()` and `ihex_next_binrec()`, delays, and firmware-class infrastructure.
- Integration role: `emi26_load_firmware()` sequences CPU reset, loader upload, FPGA bitstream upload, second loader upload, external-RAM firmware upload, then internal-RAM firmware upload; `probe()` calls it and intentionally returns `-EIO` so the post-firmware personality can re-enumerate and bind elsewhere.
- Risks: `probe()` discards the loader return value and always returns `-EIO`, so callers cannot distinguish “loaded successfully” from “load failed”; firmware download relies on hard-coded timing (`msleep(250)`); address classification is only `address <= MAX_INTERNAL_ADDRESS`.
- Study notes: the flow is specific to Anchor/EZ-USB-style devices with a soft-reset register; bulking FPGA records into up to 1023-byte writes is the main performance optimization.
