# Research: sources/bpf-next/drivers/usb/misc/idmouse.c

Source group: `group-003443-495f890b0d06`
Grouped report: `Docs/researches/groups/group-003443-495f890b0d06_research.md`

## `sources/bpf-next/drivers/usb/misc/idmouse.c`
- Purpose: character-device driver for Siemens/Cherry fingerprint hardware that captures one grayscale image per open and returns it as a PGM stream.
- Important symbols/config: image geometry constants `WIDTH`, `HEIGHT`, `HEADER`, `IMGSIZE`; vendor commands `FTIP_RESET`, `FTIP_ACQUIRE`, `FTIP_RELEASE`, `FTIP_BLINK`; and `struct usb_idmouse`.
- Dependencies: USB bulk reads, vendor control writes, autosuspend, a single bulk-IN endpoint, and a USB minor class (`idmouse%d`).
- Integration role: `open()` powers the interface, runs `idmouse_create_image()`, and stores the finished image in memory; `read()` just serves that buffer to userspace.
- Risks: only one opener is allowed at a time; the driver intentionally overrides the reported packet size with `0x200`, then falls back to the original size on failure; image validity is inferred from hard-coded border-pixel checks, so marginal captures become `-EAGAIN`.
- Study notes: the driver targets an interface class `0x0A`, not a HID path; read semantics are snapshot-based rather than streaming.
