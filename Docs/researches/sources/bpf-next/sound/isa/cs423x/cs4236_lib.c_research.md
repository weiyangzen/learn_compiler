# Research: sources/bpf-next/sound/isa/cs423x/cs4236_lib.c

Source group: `group-004228-4f055c1a2d08`
Grouped report: `Docs/researches/groups/group-004228-4f055c1a2d08_research.md`

## `sources/bpf-next/sound/isa/cs423x/cs4236_lib.c`
Purpose: CS4235/36B/37B/38B/39 extended-function backend, adding control-port access, alternate sample-rate handling, richer mixers, IEC958 controls, and PM state save/restore on top of the WSS core.

- Important symbols: `snd_cs4236_create()` wraps `snd_wss_create()`, validates the extra control port by comparing version registers, initializes control/extended registers, and installs chip callbacks (`rate_constraint`, `set_playback_format`, `set_capture_format`, suspend/resume). `snd_cs4236_mixer()` adds large hardware-specific control sets.
- PCM/rate handling: custom ratnum table `clocks[]` models the CS4236 clocking scheme; `snd_cs4236_*_format()` uses fast format-change bits plus extended DAC/ADC rate registers rather than plain WSS rate programming.
- Mixer model: many helper macros pack register/bitfield metadata; controls mix three register banks: normal WSS `image[]`, extended `eimage[]`, and control-port `cimage[]`. Separate control arrays exist for CS4235/4239, CS4236+, 3D variants, and IEC958-capable chips.
- Dependencies: WSS internals (`snd_wss_out`, `snd_wss_mce_up/down`, register images), ALSA control/TLV APIs, IEC958 constants from `sound/asoundef.h`, raw I/O on the control port.
- Integration role: this is the feature-heavy half of `snd-cs4236`; `cs4236.c` handles discovery/resources, while this file owns most codec-specific behavior.
- Risks: backend assumes the caller passed a valid `cport` for CS4236+ hardware and hard-fails otherwise. Several register initializations are magic values with hardware-specific comments, especially IEC958 (`C8 = 0x8c`). Control packing in `private_value` is dense and error-prone but conventional for ALSA mixers.
- Study notes: if hardware is not CS4236B-compatible, `snd_cs4236_create()` degrades to a plain `snd_wss_create()` wrapper. `snd_cs4236_pcm()` explicitly clears `SNDRV_PCM_INFO_JOINT_DUPLEX`, which changes duplex semantics relative to generic WSS.
