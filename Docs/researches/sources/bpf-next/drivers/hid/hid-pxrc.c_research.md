# Research: sources/bpf-next/drivers/hid/hid-pxrc.c

Source group: `group-001864-fe1ccf4886d6`
Grouped report: `Docs/researches/groups/group-001864-fe1ccf4886d6_research.md`

## `sources/bpf-next/drivers/hid/hid-pxrc.c`
- Purpose: quirk driver for the PhoenixRC 8-axis flight controller whose descriptor/data stream does not match the intended axis layout.
- Important symbols/config: `pxrc_report_fixup()` replaces the entire report descriptor with `pxrc_rdesc_fixed`, defining 8 one-byte axes including `Slider` and `Dial`. `struct pxrc_priv` caches alternating values because the device appears to multiplex one byte between slider and dial on alternating packets.
- Dependencies/integration: probe only allocates private state, parses the fixed descriptor, and starts generic HID input; raw-event path rewrites `data[1]` and `data[7]` before normal processing.
- Risks/study notes: the driver assumes the alternation pattern is strict and continuous; if packets are dropped or the hardware changes cadence, cached slider/dial values could desynchronize from reality.
