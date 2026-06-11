# Research: sources/bpf-next/drivers/usb/renesas_usbhs/common.h

Source group: `group-003449-38c1f44de1f8`
Grouped report: `Docs/researches/groups/group-003449-38c1f44de1f8_research.md`

## `sources/bpf-next/drivers/usb/renesas_usbhs/common.h`
- Purpose: central hardware register map, bit definitions, `usbhs_priv`, and shared helper declarations for the Renesas USBHS stack.
- Important symbols/config: register offsets for SYSCFG/FIFO/PIPE/INTSTS/etc., bitfields like `SCKE`, `DPRPU`, `PID_*`, and core struct `usbhs_priv` containing callbacks, driver params, extcon, reset/clocks, and submodule state.
- Dependencies/integration: included by essentially every source file in the directory; establishes the ABI between common, mod, fifo, pipe, and SoC glue.
- Risks/study notes: this header encodes controller register semantics directly, so cross-file reasoning depends heavily on these definitions staying aligned with hardware docs.
