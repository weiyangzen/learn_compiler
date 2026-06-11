# Research: sources/bpf-next/sound/pci/via82xx.c

Source group: `group-004260-49cb49706735`
Grouped report: `Docs/researches/groups/group-004260-49cb49706735_research.md`

## `sources/bpf-next/sound/pci/via82xx.c`
- Purpose: ALSA PCI audio driver for VIA VT82C686/VT8233-family southbridge audio, covering AC'97 codec access, PCM engines, mixer controls, SPDIF, optional MPU-401, and optional gameport support.
- Important symbols/configuration: module params like `ac97_clock`, `dxs_support`, `dxs_init_volume`, `nodelay`, `mpu_port`, `joystick`; register maps via `DEFINE_VIA_REGSET`; core state in `struct via82xx` and per-engine state in `struct viadev`; DXS policy enums `VIA_DXS_*`; PCI ID table `snd_via82xx_ids`.
- Dependencies: Linux PCI/IRQ/io APIs, ALSA core/PCM/AC97/control/rawmidi APIs, optional `CONFIG_GAMEPORT`; hardware behavior is split between legacy VIA686 and VIA8233/8233A/8235/8237/8251 paths.
- Integration role: `__snd_via82xx_probe()` chooses chipset model and DXS mode, `snd_via82xx_create()` sets PCI/IRQ/AC-link state, `snd_via82xx_mixer_new()` builds AC97, then `snd_via686_pcm_new()`, `snd_via8233_pcm_new()`, or `snd_via8233a_pcm_new()` publish PCM devices and mixer extras.
- Risks: pointer recovery is heavily heuristic (`calc_linear_pos`, `hwptr_done`, `lastpos`) because hardware counters are unreliable; rate sharing is global per direction via `via_rate_lock`; many chipset quirks are encoded in probe/init paths; `dxs_support` is a module-global mutated during probe, so multi-card behavior depends on probe order.
- Study notes: trace the two interrupt handlers first, then compare prepare/open paths for VIA686 vs VIA8233; the most hardware-specific logic lives in DXS/SPDIF handling, AC-link reset, and suspend/resume state restoration.
