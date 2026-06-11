# Research: sources/bpf-next/sound/isa/msnd/msnd_pinnacle.c

Source group: `group-004230-f65226c342c4`
Grouped report: `Docs/researches/groups/group-004230-f65226c342c4_research.md`

## `sources/bpf-next/sound/isa/msnd/msnd_pinnacle.c`
- Purpose: main ISA/ISA-PnP driver for MultiSound Pinnacle/Fiji, also reused for Classic via preprocessor. It probes hardware, uploads DSP firmware, handles interrupts, exposes module parameters, and wires ALSA PCM/mixer/MIDI devices.
- Important symbols: `snd_msnd_interrupt()`, `snd_msnd_reset_dsp()`, `snd_msnd_init_sma()`, `upload_dsp_code()`, `snd_msnd_initialize()`, `snd_msnd_dsp_full_reset()`, `snd_msnd_attach()`, `snd_msnd_isa_probe()`, PnP detect/suspend/resume hooks.
- Dependencies: common runtime from [`msnd.c`](#/home/sansha/Github/learn_compiler/sources/bpf-next/sound/isa/msnd/msnd.c), variant register maps from `msnd_classic.h` or `msnd_pinnacle.h`, ALSA card/PCM/rawmidi APIs, Linux firmware loader, ISA and PnP frameworks.
- Integration role: owns device lifecycle. It requests I/O/MMIO/IRQ, initializes shared SRAM queues, decodes DSP messages into PCM period advancement, optionally configures extra logical devices (MPU/IDE/joystick on Pinnacle), and registers the ALSA card.
- Risks: firmware upload/reset path is timing-sensitive and retries via `snd_msnd_dsp_full_reset()` with only a coarse `nresets` guard; `snd_msnd_eval_dsp_msg()` directly calls `snd_pcm_period_elapsed()` from IRQ context based on DSP queue contents, so queue corruption propagates immediately into ALSA state. Non-PnP Pinnacle configuration writes device config registers directly and assumes readback works.
- Study notes: this file is the control-plane half of the driver; the data-plane queue ownership and PCM buffer format live in [`msnd.c`](#/home/sansha/Github/learn_compiler/sources/bpf-next/sound/isa/msnd/msnd.c), mixer programming in [`msnd_pinnacle_mixer.c`](#/home/sansha/Github/learn_compiler/sources/bpf-next/sound/isa/msnd/msnd_pinnacle_mixer.c).
