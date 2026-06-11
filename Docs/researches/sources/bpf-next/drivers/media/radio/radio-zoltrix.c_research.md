# Research: sources/bpf-next/drivers/media/radio/radio-zoltrix.c

Source group: `group-002228-0fa54fcdd270`
Grouped report: `Docs/researches/groups/group-002228-0fa54fcdd270_research.md`

## `sources/bpf-next/drivers/media/radio/radio-zoltrix.c`
- Purpose: Zoltrix Radio Plus ISA driver with explicit support for stereo forcing/detection and signal heuristics.
- Key symbols/config: `zoltrix_s_frequency()` shifts a 45-step serialized bitmask containing the tuned frequency and stereo flag, `zoltrix_s_mute_volume()` maintains cached volume/mute state, `zoltrix_g_rxsubchans()` and `zoltrix_g_signal()` infer status from repeated port reads and magic byte values.
- Dependencies/integration: uses `radio-isa` for generic V4L2 handling; board logic is direct I/O plus sleeps/delays.
- Risks/study notes: the file comments already call out unreliable signal reads; stereo changes force a full retune; this is another reverse-engineered legacy protocol where magic values dominate.
