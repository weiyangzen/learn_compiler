# Research: sources/bpf-next/sound/isa/gus/gus_timer.c

Source group: `group-004229-28b07844d9ee`
Grouped report: `Docs/researches/groups/group-004229-28b07844d9ee_research.md`

## `sources/bpf-next/sound/isa/gus/gus_timer.c`
- Implements two ALSA timers backed by GF1 AdLib-style hardware timers.
- Timer 1 and Timer 2 use different resolutions (`80us`, `320us`), program GF1 timer registers plus AdLib control writes, and raise ALSA timer interrupts from GF1 IRQ callbacks.
- `snd_gf1_timers_init()` lazily creates timer devices and installs timer IRQ handlers; `snd_gf1_timers_done()` and `snd_gf1_timers_resume()` manage teardown/resume.
- Integration role: optional card timers exposed through ALSA timer infrastructure.
- Risks/study notes: timer start/stop directly mutate `gus->gf1.timer_enabled`, which is also used by default interrupt handlers and resume logic.
