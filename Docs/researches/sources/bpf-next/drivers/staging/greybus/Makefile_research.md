# Research: sources/bpf-next/drivers/staging/greybus/Makefile

Source group: `group-003316-e070d19f23f8`
Grouped report: `Docs/researches/groups/group-003316-e070d19f23f8_research.md`

## `sources/bpf-next/drivers/staging/greybus/Makefile`
- Purpose: object composition for Greybus staging modules.
- Important symbols/config: `obj-$(CONFIG_...)` lines, shared library-like objects such as `gb-spilib.o`, and multi-object modules like `gb-firmware-y` and `gb-audio-manager-y`.
- Dependencies/integration: directly mirrors `Kconfig`; commented-out `GB_AUDIO_MANAGER_SYSFS` block can add `audio_manager_sysfs.o` and `-DGB_AUDIO_MANAGER_SYSFS`.
- Risks: the audio-manager sysfs code is not built unless that commented block is enabled, so code in `audio_manager_sysfs.c` is effectively dormant by default.
- Study notes: `ccflags-y += -I$(src)` is needed for local trace/include usage; `gb-spilib.o` is shared by firmware and Greybus SPI.
