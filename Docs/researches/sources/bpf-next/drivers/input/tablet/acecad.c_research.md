# Research: sources/bpf-next/drivers/input/tablet/acecad.c

Source group: `group-002031-1c533eed2a2e`
Grouped report: `Docs/researches/groups/group-002031-1c533eed2a2e_research.md`

## `sources/bpf-next/drivers/input/tablet/acecad.c`
- Purpose: USB input driver for Acecad Flair / Acecad 302 tablets.
- Important symbols/config: `struct usb_acecad` owns URB, coherent 8-byte buffer, and input metadata; `usb_acecad_irq()` decodes proximity, X/Y, pressure, touch, stylus buttons; `id->driver_info` selects device-specific axis/pressure ranges.
- Dependencies/integration: standard USB interrupt-IN input driver using `usb_alloc_coherent`, `usb_fill_int_urb`, and `input_register_device`; matched by two USB IDs.
- Risks/study notes: packet parsing assumes fixed 8-byte reports; probe validates exactly one interrupt-IN endpoint; device naming/ranges branch on `driver_info`, so extending support means adding a new ID entry plus calibration block.
