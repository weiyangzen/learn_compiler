# Research: sources/bpf-next/drivers/usb/misc/emi62.c

Source group: `group-003443-495f890b0d06`
Grouped report: `Docs/researches/groups/group-003443-495f890b0d06_research.md`

## `sources/bpf-next/drivers/usb/misc/emi62.c`
- Purpose: firmware loader for the Emagic EMI 6|2m, structurally similar to `emi26.c` but with compile-time firmware flavor selection.
- Important symbols/config: `FIRMWARE_FW` is chosen by the `SPDIF` preprocessor define (`emi62/spdif.fw` vs `emi62/midi.fw`); remaining request codes/reset flow mirror the EMI26 loader.
- Dependencies: same firmware/ihex/USB control infrastructure as EMI26.
- Integration role: uploads loader, FPGA bitstream, then main firmware and returns `1` from the loader on success so probe can still fail and let the real device driver claim the re-enumerated device.
- Risks: the final loop writes internal-RAM records using `ANCHOR_LOAD_EXTERNAL`, unlike `emi26.c`, which looks suspicious in the visible code; missing firmware errors fall through with minimal diagnostics compared to EMI26; `probe()` still always returns `-EIO`.
- Study notes: this file is effectively a near-fork of EMI26 with one configurable firmware path, so comparing the two is useful for spotting device-specific differences and possible copy/paste defects.
