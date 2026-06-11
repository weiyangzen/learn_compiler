# Research: sources/bpf-next/sound/pci/pcxhr/pcxhr.h

Source group: `group-004255-d0b249dc6758`
Grouped report: `Docs/researches/groups/group-004255-d0b249dc6758_research.md`

## `sources/bpf-next/sound/pci/pcxhr/pcxhr.h`
- Purpose: shared public driver header defining the manager/card/stream/pipe state carried across the PCXHR source files.
- Important symbols:
  - Version constants: `PCXHR_DRIVER_VERSION`, `PCXHR_DRIVER_VERSION_STRING`.
  - Limits: `PCXHR_MAX_CARDS`, `PCXHR_PLAYBACK_STREAMS`, granularity constants.
  - `enum pcxhr_clock_type`: unified clock-source enum for generic boards and HR22.
  - `struct pcxhr_mgr`: global device-manager state, firmware/DSP state, locks, clock/timer/error tracking, host DMA buffer, board capability flags.
  - `struct pcxhr_stream`, `struct pcxhr_pipe`, `struct snd_pcxhr`: ALSA-facing runtime state and cached mixer settings.
- Dependencies/integration:
  - Included by all PCXHR implementation units; ties ALSA objects to low-level transport and mixer state.
  - Carries capability bits populated during probe/firmware init and later consumed by mixer/clock code.
- Risks:
  - Many behavior flags are packed as bitfields and ad hoc integers; call sites must preserve invariant relationships such as `mgr->capture_chips`, `mgr->mono_capture`, `nb_streams_capt`.
  - Cached mixer state in `struct snd_pcxhr` is source of truth for many hardware writes; missing initialization or partial rollback would desynchronize userspace-visible values from hardware.
- Study notes:
  - `snd_pcxhr` is per ALSA card, while `pcxhr_mgr` is per physical board complex.
  - The header is also the best summary of what the driver considers mutable runtime state: clocking, timers, async error counters, GPIO-ish HR22 register shadows.
