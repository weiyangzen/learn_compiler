# Research: sources/bpf-next/drivers/platform/chrome/wilco_ec/debugfs.c

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/chrome/wilco_ec/debugfs.c`
- Purpose: debugfs interface for raw Wilco EC mailbox commands plus a few convenience test/status knobs.
- Important symbols: `parse_hex_sentence()` parses free-form hex bytes; `raw_write()` builds a `wilco_ec_message` from first two bytes as message type; `raw_read()` dumps last response as hex; helper commands `h1_gpio` and `test_event` use `CMD_KB_CHROME` subcommands.
- Dependencies/config: debugfs, Wilco mailbox API, EC mailbox size constants.
- Integration role: debug-only escape hatch into low-level mailbox traffic, created by the core driver’s child platform device.
- Risks: global singleton `debug_info` assumes one device; raw interface bypasses higher-level validation and can issue arbitrary commands; response persists only until first read.
- Study notes: the raw file expects a hex sentence, not binary; message type is two bytes big-endian-combined from parsed input.
