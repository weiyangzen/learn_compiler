# Research: sources/bpf-next/drivers/parport/probe.c

Source group: `group-002944-94c11ed5645f`
Grouped report: `Docs/researches/groups/group-002944-94c11ed5645f_research.md`

## `sources/bpf-next/drivers/parport/probe.c`
- Purpose: IEEE 1284 device-ID probing and parsing layer, turning raw device ID strings into `parport_device_info` fields and kernel log output.
- Important symbols/config: `classes[]` maps class tokens to descriptions; `parse_data()` tokenizes semicolon-separated `KEY:VALUE` pairs, normalizes keys, fills `mfr/model/class/cmdset/description`, and infers printer class from `PJL`/`PCL`. `parport_read_device_id()` implements the low-level length-handling heuristics, while `parport_device_id()` performs open/claim/negotiate/read/release.
- Dependencies/integration: depends on generic parport operations such as `parport_open`, `parport_claim_or_block`, `parport_negotiate`, and `parport_read`. Parsed data lands in `port->probe_info[device + 1]`, which matches the procfs autoprobe reporting in `procfs.c`.
- Risks/study notes: the read path explicitly handles multiple broken-device conventions for ID length (big-endian, little-endian, off-by-two, endless nibble streams). The parser mutates and frees previously stored strings, so repeated probe runs update state rather than append to it.
