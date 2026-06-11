# Research: sources/bpf-next/arch/m68k/atari/atasound.c

Source group: `group-000753-96d83a49e49c`
Grouped report: `Docs/researches/groups/group-000753-96d83a49e49c_research.md`

## `sources/bpf-next/arch/m68k/atari/atasound.c`
- Purpose: simple Atari beep and Microwire sound-control support.
- Important symbols: `atari_microwire_cmd()` and `atari_mksound()`; PSG constants `PSG_FREQ` and `PSG_ENV_FREQ_10`.
- Dependencies: TT Microwire registers, YM sound chip registers, and IRQ-safe register programming.
- Integration role: provides machine beep functionality via `mach_beep` and Microwire control for platform init.
- Risks/study notes: `atari_mksound()` directly reprograms PSG mixer and envelope state, so concurrent audio users must coordinate. Microwire command path busy-waits until hardware finishes sending.
