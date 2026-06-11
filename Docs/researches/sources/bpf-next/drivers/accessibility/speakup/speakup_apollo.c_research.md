# Research: sources/bpf-next/drivers/accessibility/speakup/speakup_apollo.c

Source group: `group-001017-0d2a5e708d89`
Grouped report: `Docs/researches/groups/group-001017-0d2a5e708d89_research.md`

## `sources/bpf-next/drivers/accessibility/speakup/speakup_apollo.c`
- Purpose: driver for Apollo II synthesizers over tty transport, with a custom catch-up loop.
- Important symbols/config: `synth_apollo`; vars include `voice` and `lang`; `do_catch_up` toggles RTS via `tiocmset` if output stalls; sysfs group `apollo`.
- Dependencies: `spk_ttyio_ops`, UART modem-control constants, shared synth buffer/var infrastructure.
- Integration role: integrates Apollo-specific command syntax and pacing while still depending on the generic tty line discipline.
- Risks: catch-up loop peeks then writes before consuming the buffer, so retries depend on the same character remaining queued; hardware-flow fallback via RTS toggling is Apollo-specific and timing-sensitive.
- Study notes: this file is one of the few tty-backed drivers that overrides `spk_do_catch_up` with custom pacing logic.
