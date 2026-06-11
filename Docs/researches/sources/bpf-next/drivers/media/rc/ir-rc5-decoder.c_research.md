# Research: sources/bpf-next/drivers/media/rc/ir-rc5-decoder.c

Source group: `group-002230-019f5abb7b89`
Grouped report: `Docs/researches/groups/group-002230-019f5abb7b89_research.md`

## `sources/bpf-next/drivers/media/rc/ir-rc5-decoder.c`
- Raw decoder/encoder for RC5, RC5X-20, and StreamZap-style RC5-SZ in rc-core.
- `ir_rc5_decode()` is a Manchester state machine with an RC5X gap detector (`STATE_CHECK_RC5X`); the encoder selects among `ir_rc5_timings`, `ir_rc5x_timings`, and `ir_rc5_sz_timings`.
- Depends on enabled protocol masks in `dev->enabled_protocols`, rc-core Manchester helpers, and protocol-specific bit extraction logic.
- Study note: protocol selection is length- and gap-sensitive; the same prefix can flow into RC5, RC5X, or RC5-SZ depending on observed structure and enabled masks.
