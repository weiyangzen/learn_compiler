# Research: sources/bpf-next/drivers/hid/hid-mf.c

Source group: `group-001863-a91825a87fa8`
Grouped report: `Docs/researches/groups/group-001863-a91825a87fa8_research.md`

## `sources/bpf-next/drivers/hid/hid-mf.c`
- Purpose: force-feedback support for several Mayflash controller adapters that enumerate with DragonRise IDs.
- Important symbols: `struct mf_device` wraps the output report; `mf_play()` rescales 16-bit rumble magnitudes to 8-bit report values; `mf_init()` walks output reports and corresponding input devices.
- Dependencies: HID core, memless FF, and Mayflash-specific VID/PID table with optional `HID_QUIRK_MULTI_INPUT`.
- Integration role: probe applies quirks, starts generic HID handling with FF disabled, then binds each output report to one input device and installs a rumble callback.
- Behavior notes: initialization zeroes the two rumble bytes and sends an initial report for each adapter port.
- Risks: pairing between output reports and input devices depends on list order matching hardware expectations; initialization aborts on the first malformed report/input mismatch; the driver assumes field 0 has at least two values per report.
- Study notes: compared with `hid-megaworld.c`, this one handles multi-input adapters by iterating report and input lists in lockstep.
