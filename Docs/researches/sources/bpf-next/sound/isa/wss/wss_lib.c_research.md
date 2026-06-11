# Research: sources/bpf-next/sound/isa/wss/wss_lib.c

Source group: `group-004232-b4b54cde4082`
Grouped report: `Docs/researches/groups/group-004232-b4b54cde4082_research.md`

## `sources/bpf-next/sound/isa/wss/wss_lib.c`
Purpose: common ALSA codec/PCM/timer/mixer support for CS4231/CS4232/CS4236/InterWave/AD1848-family WSS-compatible chips.

Important symbols/configuration: `freq_bits[]` and `rates[]` define the supported discrete sample clocks and rate constraints. `snd_wss_out/in`, `snd_cs4236_ext_out/in`, `snd_wss_mce_up/down` are the core register access and mode-change primitives. `snd_wss_probe()` detects chip variants; `snd_wss_create()` claims resources and initializes hardware. PCM flow is implemented by `snd_wss_*_open/prepare/trigger/pointer`, interrupt handling by `snd_wss_interrupt()`, timer support by `snd_wss_timer()`, and mixer controls by `snd_wss_mixer()` plus exported single/double control helpers.

Dependencies: ALSA core/PCM/timer/control APIs, ISA DMA APIs, raw port I/O, chip constants/macros from `sound/wss.h`, and kernel PM hooks.

Integration role: this is the reusable backend used by multiple legacy ISA drivers. It hides variant detection, resource bring-up, register caching, calibration/MCE sequencing, DMA programming, interrupt dispatch, and mixer/timer registration behind a single `struct snd_wss`.

Risks: MCE/calibration timing is hardware-sensitive and full of variant-specific branches; regressions here can break probe or cause noise/clicks. Register-cache correctness matters because many control paths write `chip->image[]` and assume it mirrors hardware. Single-DMA half-duplex behavior and InterWave exceptions are scattered through PCM and IRQ paths. Suspend/resume restores cached registers blindly except for select skips.

Study notes: follow the lifecycle `snd_wss_create()` -> `snd_wss_probe()` -> `snd_wss_init()` -> `snd_wss_pcm()/timer()/mixer()`. The chip differentiation logic in `snd_ad1848_probe()` and `snd_wss_probe()` is central to understanding later special cases.
