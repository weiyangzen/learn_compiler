# Research: sources/bpf-next/drivers/usb/serial/ftdi_sio_ids.h

Source group: `group-003452-a7bcce2aae51`
Grouped report: `Docs/researches/groups/group-003452-a7bcce2aae51_research.md`

## `sources/bpf-next/drivers/usb/serial/ftdi_sio_ids.h`
- Purpose: compile-time VID/PID catalog for devices that should bind to the FTDI USB-serial driver family. It is data-only; no logic.
- Important symbols: `FTDI_VID` and the large sets of `*_PID`/`*_VID` macros. The file is split into FTDI-native IDs, third-party IDs using `FTDI_VID`, and third-party VID/PID pairs for non-FTDI vendors.
- Dependencies: meant to be consumed by driver match tables in FTDI-related source; the comments also imply maintenance rules such as numeric sorting within sections.
- Integration role: this header effectively defines driver coverage. Adding or removing a macro here changes which USB devices can be recognized elsewhere at build time.
- Risks: manual curation makes duplication, stale comments, and naming inconsistency easy (`FTDI_DMX4ALL`, mixed-case hex, vendor-specific naming styles). A wrong ID can cause accidental binding or missed device support. The “brick PID” `0x0000` is a deliberate compatibility exception.
- Study notes: the file mixes single IDs, device families, and very large ranges expressed as one macro per PID (for example the Matrix Orbital block), so downstream tables may rely on broad mechanical inclusion rather than compact range logic.
