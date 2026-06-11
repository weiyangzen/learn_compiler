# Research: sources/bpf-next/drivers/media/rc/ir-jvc-decoder.c

Source group: `group-002230-019f5abb7b89`
Grouped report: `Docs/researches/groups/group-002230-019f5abb7b89_research.md`

## `sources/bpf-next/drivers/media/rc/ir-jvc-decoder.c`
- Raw decoder/encoder for JVC pulse-distance protocol in rc-core.
- `ir_jvc_decode()` uses a compact state machine with explicit repeat detection: first full frame emits `rc_keydown()`, later identical no-header frames emit `rc_repeat()`. `ir_jvc_encode()` delegates modulation to `ir_raw_gen_pd()`.
- Important constants are the JVC timing macros and `ir_jvc_timings`; dependencies are `bitrev8()` and rc-core raw helper APIs.
- Study note: the code stores both `bits` and `old_bits`, making the repeat path easy to compare against the hardware-decoder implementation in `img-ir-jvc.c`.
