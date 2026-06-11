# Research: sources/bpf-next/drivers/accessibility/speakup/speakup_keypc.c

Source group: `group-001017-0d2a5e708d89`
Grouped report: `Docs/researches/groups/group-001017-0d2a5e708d89_research.md`

## `sources/bpf-next/drivers/accessibility/speakup/speakup_keypc.c`
- Purpose: driver for the Keynote Gold PC internal synthesizer.
- Important symbols/config: `synth_keypc`; small vars set (`caps`, `rate`, `pitch`, `direct`); status helpers `synth_writable/full`; `oops()` dumps four status bytes on timeout; custom `synth_immediate`, `do_catch_up`, `synth_flush`, `synth_probe`.
- Dependencies: direct port probing/reservation, shared var/sysfs code.
- Integration role: another direct-hardware synth module with its own port signature and pacing model.
- Risks: probe only checks for input byte `0x80`; timeout behavior in output loops can abort speech entirely; `full` and `writable` semantics are device-specific and polled with fixed delays.
- Study notes: `module_param_hw_named(port, ...)` supports forced I/O base override.
