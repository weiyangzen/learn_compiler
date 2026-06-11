# Research: sources/bpf-next/drivers/media/usb/gspca/konica.c

Source group: `group-002256-93593ba3bfa8`
Grouped report: `Docs/researches/groups/group-002256-93593ba3bfa8_research.md`

## `sources/bpf-next/drivers/media/usb/gspca/konica.c`
- Purpose: Driver for Konica-chipset cameras such as Intel YC76, notable for using two isochronous endpoints in parallel.
- Important symbols: `sd_start` manually creates four URBs because `cam.no_urb_create = 1`; `sd_isoc_irq` pairs a status URB and data URB by `start_frame`, using status bytes to detect frame starts, padding drops, and snapshot button state; register helpers `reg_w` / `reg_r` talk to vendor requests `0x02`/`0x03`.
- Dependencies/integration: Uses GSPCA only for high-level device lifecycle and control registration; low-level URB creation/submission is custom because the core assumes one transfer endpoint.
- Risks: Synchronization between status and data URBs depends on matching `start_frame`; packet data sizes and status packet lengths are assumed; control changes stop and restart streaming around every register write.
- Study notes: Input-button support is implemented through `other_input = 1` and status-bit polling inside the isoc IRQ path.
