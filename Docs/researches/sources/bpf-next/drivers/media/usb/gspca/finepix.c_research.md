# Research: sources/bpf-next/drivers/media/usb/gspca/finepix.c

Source group: `group-002256-93593ba3bfa8`
Grouped report: `Docs/researches/groups/group-002256-93593ba3bfa8_research.md`

## `sources/bpf-next/drivers/media/usb/gspca/finepix.c`
- Purpose: Fujifilm FinePix webcam-mode subdriver that retrieves JPEG frames over bulk transfers using a worker thread.
- Important symbols: `command()` sends 12-byte reset/frame-request control payloads; `dostream()` loops requesting a frame then reading `0x2000` chunks until short read or JPEG EOI (`0xffd9`); `NEXT_FRAME_DELAY` is critical to avoid stale frames/disconnects.
- Dependencies/integration: Uses GSPCA bulk mode with `bulk_nurbs == 0`, meaning the subdriver drives synchronous bulk reads itself from a workqueue; `sd_stop0` flushes that worker.
- Risks: Timing-sensitive protocol; timeout paths restart the loop rather than surfacing detailed errors; no controls; assumes `urb[0]` and its pipe are already provisioned by core.
- Study notes: `fpix_mode` is fixed to JPEG 320x240; startup sequence resets device, drains one bulk response, requests one frame, clears halt, then schedules the worker.
