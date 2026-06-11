# Research: sources/bpf-next/sound/isa/sb/sb8_main.c

Source group: `group-004231-ecf267dd196c`
Grouped report: `Docs/researches/groups/group-004231-ecf267dd196c_research.md`

## `sources/bpf-next/sound/isa/sb/sb8_main.c`
Purpose: low-level PCM engine for 8-bit SB hardware and Jazz16 variants, including rate/channel constraints, DSP programming, DMA control, and PCM interrupt handling.

Important symbols/config:
- Clock model is encoded via `SB8_CLOCK`, `snd_ratnum clock`, and hw rules `snd_sb8_hw_constraint_rate_channels()` / `snd_sb8_hw_constraint_channels_rate()`.
- `snd_sb8_playback_prepare()` and `snd_sb8_capture_prepare()` choose DSP command families by hardware generation (`SB_HW_10`, `SB_HW_20`, `SB_HW_201`, `SB_HW_PRO`, `SB_HW_JAZZ16`) and stereo/high-speed rules.
- Mono/stereo filter and mixer side effects are handled directly around high-speed stereo mode.
- `snd_sb8_open()` mutates runtime capabilities based on chip type, DMA width, and special Jazz16/Pro behavior.

Dependencies/integration:
- Exported `snd_sb8dsp_pcm` and `snd_sb8dsp_interrupt` are called by `sb8.c`.
- Uses common DSP primitives from `sb_common.c`.
- MIDI support is separate in `sb8_midi.c`, but this file shares `chip->open`/`chip->mode` state with it.

Risks/study notes:
- `chip->force_mode16` is reused as temporary storage for saved filter register values in stereo paths; that dual use is non-obvious.
- Several paths busy-program the DSP while holding spinlocks and assume hardware responsiveness.
- Interrupt handler switches on exact `chip->mode`; mixed or unexpected bit combinations would be fragile.
- Comment explicitly says maintainers lacked direct access to old SB8 cards, so code quality likely reflects limited hardware validation.
