# Research: sources/bpf-next/drivers/input/joystick/zhenhua.c

Source group: `group-002017-656efd325c30`
Grouped report: `Docs/researches/groups/group-002017-656efd325c30_research.md`

## `sources/bpf-next/drivers/input/joystick/zhenhua.c`
- Purpose: serio/input driver for RC transmitters speaking the 5-byte Zhen Hua protocol.
- Important symbols: `zhenhua_interrupt()` handles packet sync and bit reversal; `zhenhua_process_packet()` reports four analog channels.
- Configuration/protocol: wire bytes are bit-reversed before storage (`bitrev8()`); raw sync byte is `0xef`, which becomes `0xf7` after reversal, matching the comment. The remaining bytes are direct axis samples.
- Dependencies/integration: `serio` transport; one input device exposing `ABS_X`, `ABS_Y`, `ABS_Z`, and `ABS_RZ`.
- Risks: no checksum or range validation beyond sync-byte detection; any framing loss relies on seeing the next sync byte.
- Study notes: this is effectively the smallest possible serial joystick parser in the set, useful as a baseline against the more complex protocol drivers nearby.
