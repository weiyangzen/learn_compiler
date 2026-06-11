# Research: sources/bpf-next/drivers/hid/hid-corsair-void.c

Source group: `group-001857-5fabc1ce81d8`
Grouped report: `Docs/researches/groups/group-001857-5fabc1ce81d8_research.md`

## `sources/bpf-next/drivers/hid/hid-corsair-void.c`
- Purpose: HID driver for Corsair Void wired/wireless headsets, exposing battery, firmware, microphone-up state, wireless connection status, alert triggering, and sidetone controls.
- Important symbols/config: request/report IDs `0xC9`, `0xCA`, `0xFF`, status report `0x64`, firmware report `0x66`; `struct corsair_void_drvdata` tracks battery, mic, connection, firmware, delayed refresh work, and deferred battery add/remove/update flags; sysfs attrs include `fw_version_*`, `microphone_up`, `send_alert`, `set_sidetone`, `sidetone_max`.
- Dependencies: HID raw requests, USB control transfers for wired sidetone, power-supply subsystem, workqueues/delayed work, USB wireless status notification helpers.
- Integration role: `probe` parses, creates sysfs, starts HID, and schedules delayed status/firmware refreshes; `raw_event` decodes incoming receiver packets, updates cached state, and adds/removes a power-supply instance on wireless headset connect/disconnect.
- Risks/study notes: packet semantics are partially reverse-engineered in comments; battery registration is asynchronous and state-change driven, so teardown ordering matters; wireless/headset presence and firmware state are intentionally reset on disconnect, which is a key behavior to remember when reading sysfs.
