# Research: sources/bpf-next/sound/isa/galaxy/galaxy.c

Source group: `group-004229-28b07844d9ee`
Grouped report: `Docs/researches/groups/group-004229-28b07844d9ee_research.md`

## `sources/bpf-next/sound/isa/galaxy/galaxy.c`
- Shared Aztech Galaxy driver body; handles module params, SB DSP probing, WSS mode/config, board config-port programming, ALSA WSS/MPU/OPL3 device creation, and ISA driver registration.
- `snd_galaxy_match()` is the main policy layer: it validates user-supplied ports/IRQs/DMAs, translates them into `config[]` and `wss_config[]`, enforces duplex and MPU constraints, and warns when optional MPU/FM are omitted.
- Hardware bring-up uses simple SB DSP helpers (`dsp_reset`, `dsp_get_version`, `dsp_command`) to confirm Galaxy firmware version and switch between SB8 and WSS modes. `galaxy_set_config()` writes the chip-specific config register width defined by the wrapper.
- Runtime audio is delegated to existing ALSA subsystems: `snd_wss_create/pcm/mixer/timer`, `snd_mpu401_uart_new`, and `snd_opl3_*`. Private cleanup restores WSS/config register state on card free.
- Risks/study notes: shared implementation is macro-driven and not type-safe; misdefined wrapper macros silently corrupt config programming. Also note the explicit AZT1605 reset-after-mode-switch quirk and strict parameter validation instead of auto-detection.
