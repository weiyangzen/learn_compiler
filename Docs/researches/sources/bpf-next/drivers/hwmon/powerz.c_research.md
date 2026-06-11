# Research: sources/bpf-next/drivers/hwmon/powerz.c

Source group: `group-001896-f0098f779770`
Grouped report: `Docs/researches/groups/group-001896-f0098f779770_research.md`

## `sources/bpf-next/drivers/hwmon/powerz.c`
- Purpose: USB hwmon driver for ChargerLAB POWER-Z testers.
- Important symbols: `struct powerz_sensor_data` describes the binary reply layout; a single URB is reused in a two-stage command-then-data flow via `powerz_usb_cmd_complete()` and `powerz_usb_data_complete()`.
- Dependencies/config: USB core, hwmon core, DMA grouping annotations, completions and mutexes.
- Integration role: `powerz_read()` triggers a 4-byte bulk command, waits up to 5 ms for completion, then interprets the packed reply into voltage/current/temperature channels and labels.
- Risks/study notes: protocol layout includes unnamed padding fields, so ABI stability depends on the device firmware remaining compatible; timeout and short-packet checks are strict; disconnect path nulls `urb` under lock to protect concurrent reads.
