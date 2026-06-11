# Research: sources/bpf-next/drivers/usb/storage/option_ms.c

Source group: `group-003459-c3cc4b82e2c0`
Grouped report: `Docs/researches/groups/group-003459-c3cc4b82e2c0_research.md`

## `sources/bpf-next/drivers/usb/storage/option_ms.c`
- Purpose: ZeroCD mode-switch helper for Option mobile broadband devices that initially enumerate as mass storage.
- Important symbols/config: module param `option_zero_cd` selects `ZCD_FORCE_MODEM` or `ZCD_ALLOW_MS`; `option_inquiry()` sends a handcrafted BOT CBW-like inquiry and validates vendor strings `"Option"` / `"ZCOPTION"`; `option_rezero()` sends a fixed vendor message to switch modes.
- Dependencies/integration: intended as an init hook from the unusual-device table; uses only usb-storage bulk helpers and returns `-EIO` after a successful mode switch so the storage interface tears down and the modem personality can re-enumerate.
- Risks/study notes: command blocks and expected replies are hard-coded magic bytes; reply/CSW contents are mostly ignored beyond vendor detection; this is a policy shim, not a storage transport.
