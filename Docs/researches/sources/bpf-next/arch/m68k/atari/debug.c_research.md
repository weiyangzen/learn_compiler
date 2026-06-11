# Research: sources/bpf-next/arch/m68k/atari/debug.c

Source group: `group-000753-96d83a49e49c`
Grouped report: `Docs/researches/groups/group-000753-96d83a49e49c_research.md`

## `sources/bpf-next/arch/m68k/atari/debug.c`
- Purpose: Atari early/debug console support over MFP serial, SCC serial, MIDI, or parallel port.
- Important symbols: `atari_console_driver`, device-specific `*_console_write()` functions, initialization helpers `atari_init_mfp_port()`, `atari_init_scc_port()`, `atari_init_midi_port()`, and early-param parser `atari_debug_setup()`.
- Dependencies: raw Atari serial/parallel hardware blocks, `register_console()`, and `early_param("debug", ...)`.
- Integration role: lets early boot logging bypass normal TTY drivers and go straight to selected hardware.
- Risks/study notes: SCC init is timing-sensitive and uses hand-coded register programming plus coarse delays. Parallel console path can silently disable itself if the printer never responds. Early setup directly mutates hardware state used later by real drivers.
