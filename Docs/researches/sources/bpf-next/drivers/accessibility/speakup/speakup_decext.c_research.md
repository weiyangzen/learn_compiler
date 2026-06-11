# Research: sources/bpf-next/drivers/accessibility/speakup/speakup_decext.c

Source group: `group-001017-0d2a5e708d89`
Grouped report: `Docs/researches/groups/group-001017-0d2a5e708d89_research.md`

## `sources/bpf-next/drivers/accessibility/speakup/speakup_decext.c`
- Purpose: driver for DECtalk External synthesizers.
- Important symbols/config: `synth_decext` with `SF_DEC`; vars include `inflection`, `punct`, `voice`; `read_buff_add` tracks XOFF/fullness in `last_char`; `do_catch_up` preserves DEC command escape state with `in_escape`; `synth_flush` emits `"\033P;10z\033\\"`.
- Dependencies: tty transport ops, shared buffer/var helpers, DEC-specific punctuation behavior in core code via `SF_DEC`.
- Integration role: DEC family driver that feeds control/status from incoming bytes back into output pacing and flush semantics.
- Risks: fullness is inferred from a single volatile `last_char`; escape-state tracking is local and can desynchronize if reads/writes are lost; flush depends on device-specific escape sequence correctness.
- Study notes: `SF_DEC` is consumed by core speech formatting to avoid spelling punctuation inside DEC alpha strings.
