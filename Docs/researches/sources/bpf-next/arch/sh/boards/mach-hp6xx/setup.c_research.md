# Research: sources/bpf-next/arch/sh/boards/mach-hp6xx/setup.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-hp6xx/setup.c`
Purpose: base HP6xx board setup and device registration. Important symbols: platform devices for CF IDE, `jornada680_kbd`, and `dac_audio`; `dac_audio_start/stop()` manipulate both HD64461 and PKDR speaker bits around SH DAC enable/disable; `hp6xx_setup()` configures companion-chip standby and touchscreen scan pins. Dependencies/integration: machine vector provides `mv_setup` and `mv_init_irq`, while devices are registered via `device_initcall`. Risks/study: many writes assume exact HD64461 / port register defaults, and audio control toggles two speaker paths for different submodels.
