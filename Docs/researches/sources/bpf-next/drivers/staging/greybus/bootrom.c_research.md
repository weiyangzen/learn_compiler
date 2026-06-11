# Research: sources/bpf-next/drivers/staging/greybus/bootrom.c

Source group: `group-003316-e070d19f23f8`
Grouped report: `Docs/researches/groups/group-003316-e070d19f23f8_research.md`

## `sources/bpf-next/drivers/staging/greybus/bootrom.c`
- Purpose: Greybus Bootrom driver that serves staged firmware to modules, tracks request sequencing with timeouts, and handles post-download readiness.
- Important symbols: `struct gb_bootrom`, `enum next_request_type`, `gb_bootrom_firmware_size_request()`, `gb_bootrom_get_firmware()`, `gb_bootrom_ready_to_boot()`, `find_firmware()`, `bootrom_es2_fixup_vid_pid()`.
- Dependencies/integration: uses Greybus bootrom protocol ops, Linux firmware loader, delayed work for timeouts, and Greybus interface identity fields to build the firmware filename.
- Risks: protocol flow is stateful and timeout-driven; wrong ordering frees the cached firmware and leaves boot incomplete. Only stage-2 firmware is supported. Firmware-name construction depends on multiple interface IDs and an `s2l.tftf` suffix, so identity fixups materially affect which blob is loaded.
- Study notes: probe first enables TX, negotiates protocol version, optionally patches VID/PID for ES2-like interfaces, enables the full connection, arms the first timeout, then sends `AP_READY`.
