# Research: sources/bpf-next/sound/pci/pcxhr/pcxhr_mixer.c

Source group: `group-004255-d0b249dc6758`
Grouped report: `Docs/researches/groups/group-004255-d0b249dc6758_research.md`

## `sources/bpf-next/sound/pci/pcxhr/pcxhr_mixer.c`
- Purpose: generic ALSA mixer/control implementation for PCXHR boards, covering analog/digital volumes, playback switches, monitoring, capture source, clock mode/rates, and IEC958 status control.
- Important symbols:
  - Analog level helpers and scales: `pcxhr_update_analog_audio_level()`, `pcxhr_control_analog_level`.
  - Digital path controls: `pcxhr_update_playback_stream_level()`, `pcxhr_update_audio_pipe_level()`, `snd_pcxhr_pcm_vol`, `pcxhr_control_pcm_switch`.
  - Monitoring controls: `pcxhr_control_monitor_vol`, `pcxhr_control_monitor_sw`.
  - Source/clock controls: `pcxhr_set_audio_source()`, `pcxhr_control_audio_src`, `pcxhr_control_clock_type`, `pcxhr_control_clock_rate`.
  - IEC958 helpers: `pcxhr_iec958_*` variants for playback/capture mask/data.
  - `pcxhr_create_mixer()`, `pcxhr_init_audio_levels()`.
- Dependencies/integration:
  - Uses generic DSP messaging from `pcxhr_core`.
  - Branches to `hr222_*` helpers for stereo-board hardware differences.
  - Consumes board capability flags from `pcxhr_mgr` to shape enum item counts and routing behavior.
- Risks:
  - Many controls update hardware immediately under `mixer_mutex`; failures mostly return changed state without rollback of cached software values.
  - Capture-source enum size depends on `board_has_aes1` and `board_has_mic`; mismatches in capability detection would expose invalid userspace choices.
  - IEC958 write path updates bits incrementally per changed bit, which is correct but potentially slow and harder to debug.
- Study notes:
  - The mixer is heavily state-cached in `struct snd_pcxhr`; hardware is programmed from cached values, not read back.
  - Monitoring and digital playback use distinct DSP commands: stream-level adjust for playback substreams, audio-level adjust for per-pipe monitoring/capture.
  - The first card owns shared board-wide controls such as clock mode/rates.
