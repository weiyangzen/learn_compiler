# Research: sources/bpf-next/sound/isa/sb/sb_mixer.c

Source group: `group-004231-ecf267dd196c`
Grouped report: `Docs/researches/groups/group-004231-ecf267dd196c_research.md`

## `sources/bpf-next/sound/isa/sb/sb_mixer.c`
Purpose: shared mixer register I/O plus ALSA control construction for multiple SB-family mixer chips and clones, including suspend/resume register save sets.

Important symbols/config:
- `snd_sbmixer_write()` / `snd_sbmixer_read()` wrap mixer addr/data ports with short delays.
- Generic control handlers implement single-value, double-value, SB16 input-route, SB Pro mux, DT019x capture source, and ALS4000 mono route semantics.
- Static control tables (`snd_sb20_controls`, `snd_sbpro_controls`, `snd_sb16_controls`, `snd_dt019x_controls`, `snd_als4000_controls`) encode the mixer topology.
- `snd_sbmixer_new()` selects control/init tables by `chip->hardware`; PM save sets are likewise hardware-specific.

Dependencies/integration:
- Called from both `sb8.c` and `sb16.c`; suspend/resume hooks are used by all SB-family PM handlers.
- Depends on macros/types from `sound/sb.h` such as `SB_SINGLE`, `SB_DOUBLE`, `SB16_INPUT_SW`, and register constants.

Risks/study notes:
- ALS4000 initialization calls `snd_sbmixer_init()` twice, effectively layering generic SB16 controls and ALS4000-specific ones; that is intentional but easy to misread.
- The control tables encode bitfields compactly in `private_value`; extending them requires care with shift/mask packing.
- Some comments flag incomplete hardware understanding, especially ALS4000 3D controls and DT019x synth/main capture aliasing.
