# Research: sources/bpf-next/sound/pci/rme96.c

Source group: `group-004256-764a93434982`
Grouped report: `Docs/researches/groups/group-004256-764a93434982_research.md`

## `sources/bpf-next/sound/pci/rme96.c`
Purpose: ALSA PCI driver for the RME Digi96 family, including S/PDIF and ADAT devices plus model-specific analog input/output support, suspend/resume state save, and DAC volume control.

Important symbols/configuration:
- Module params: `index`, `id`, `enable`.
- Device state: `struct rme96` caches main/additional registers (`wcreg`, `rcreg`, `areg`), analog DAC volume, separate playback/capture pointers, suspend buffers, PCM state, and IEC958 control state.
- MMIO layout separates play/record buffers and positions (`RME96_IO_PLAY_BUFFER`, `RME96_IO_REC_BUFFER`, `RME96_IO_GET_*`, `RME96_IO_CONFIRM_*_IRQ`), unlike `rme32`.
- Model macros such as `RME96_HAS_ANALOG_IN/OUT`, `RME96_DAC_IS_1852/1855`, and input/clock enums drive large parts of the control behavior.

Dependencies and integration role:
- Depends on ALSA PCM/control/proc and PCI PM.
- Probe path `snd_rme96_create()` maps MMIO, creates S/PDIF PCM and optional ADAT PCM, initializes hardware defaults, resets ADC/DAC, restores analog volume defaults, and registers controls/proc entries.
- Playback and capture are fully separate in hardware, with distinct trigger paths (`snd_rme96_playback_trigger()`, `snd_rme96_capture_trigger()`) and IRQ bits (`RME96_RCR_IRQ`, `RME96_RCR_IRQ_2`).
- Suspend/resume preserves DMA pointers and whole buffers in `vmalloc`ed shadow storage and replays DAC/ADC setup on resume.

Risks:
- Period size is restricted to `2048` or `8192` bytes and shared between playback and capture; `snd_rme96_set_period_properties()` programs interrupt mode directly from this choice.
- Analog-input handling is model/revision sensitive; `snd_rme96_setinputtype()` contains special PAD/PST/XLR/analog cases and rate downgrades for older revisions.
- DAC volume restoration is timing-sensitive: some rate changes require DAC reset plus deferred `snd_rme96_apply_dac_volume()` after `usleep_range()`.
- Suspend buffer allocation happens only when `CONFIG_PM_SLEEP` is enabled; resume correctness depends on those buffers existing and the hardware accepting restored positions verbatim.

Study notes:
- This driver is a cleaner baseline than `rme32.c` because playback and capture have separate hardware engines.
- Read `snd_rme96_create()` for board initialization, then `snd_rme96_capture_getrate()` / `snd_rme96_playback_setrate()` for clocking rules, and `snd_rme96_write_SPI()` / `snd_rme96_apply_dac_volume()` for analog-output specifics.
- The control layer is richer than `rme32`: IEC958 status, input connector, loopback, clock source, monitor tracks, attenuation, and DAC playback volume.
