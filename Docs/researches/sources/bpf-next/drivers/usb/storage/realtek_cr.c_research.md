# Research: sources/bpf-next/drivers/usb/storage/realtek_cr.c

Source group: `group-003459-c3cc4b82e2c0`
Grouped report: `Docs/researches/groups/group-003459-c3cc4b82e2c0_research.md`

## `sources/bpf-next/drivers/usb/storage/realtek_cr.c`
- Purpose: Realtek RTS51xx card-reader driver with custom BOT wrappers, vendor memory/status commands, auto-delink configuration, and optional runtime-PM/autosuspend behavior.
- Important symbols/config: `rts51x_chip` holds per-reader status blocks, flags, power state, and a backup of the original protocol handler; `rts51x_bulk_transport()` / `_special()` build BOT CBW/CSW traffic manually; many helpers read/write internal registers (`0xFE47`, `0xFE77`, etc.) to configure auto-delink and oscillator behavior; `CONFIG_REALTEK_AUTOPM` adds state machine `RTS51X_STAT_*` and timer-driven suspend logic.
- Dependencies/integration: init hook `init_realtek_cr()` allocates chip state, derives max LUN with class control request, probes per-LUN status, then may replace `us->proto_handler` with `rts51x_invoke_transport()` to intercept selected SCSI commands around autosuspend; custom probe also supplies its own USB suspend/resume callbacks.
- Risks/study notes: dense device-ID/firmware-specific magic with many register writes and duplicated status parsing; stateful autosuspend path alters normal SCSI semantics for `TEST_UNIT_READY` and `ALLOW_MEDIUM_REMOVAL`; visible code includes suspicious register/address mixups in power-down autodelink handling; static locals like `card_first_show` are shared across devices.
