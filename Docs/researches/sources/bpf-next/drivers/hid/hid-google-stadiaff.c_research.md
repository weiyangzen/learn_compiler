# Research: sources/bpf-next/drivers/hid/hid-google-stadiaff.c

Source group: `group-001859-39c4a38d3978`
Grouped report: `Docs/researches/groups/group-001859-39c4a38d3978_research.md`

## `sources/bpf-next/drivers/hid/hid-google-stadiaff.c`
Purpose: adds rumble support for Google Stadia controllers over USB and Bluetooth.

- Important symbols/config: `STADIA_FF_REPORT_ID` identifies the output report; `struct stadiaff_device` stores magnitudes, work item, lock, and removal flag.
- Dependencies: HID report validation, memless FF, workqueues, spinlocks.
- Integration role: `stadia_probe()` disables generic FF, starts HID, then `stadiaff_init()` validates the rumble report and registers `FF_RUMBLE`. `stadiaff_play()` only updates cached state and schedules work; `stadiaff_work()` writes the actual report.
- Risks: assumes report field 0 contains exactly two magnitude values; async work means last-write-wins semantics under rapid updates; remove path must race-proof against queued work, handled by `removed` + `cancel_work_sync()`.
- Study notes: cleaner than older FF drivers because it validates the exact report ID instead of assuming first output report.
