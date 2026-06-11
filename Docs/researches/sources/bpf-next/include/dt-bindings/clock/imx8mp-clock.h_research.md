# Research: sources/bpf-next/include/dt-bindings/clock/imx8mp-clock.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/imx8mp-clock.h`
i.MX8MP is a large multi-domain 8M Plus binding with core/bus/media/NPU/audio roots, many derived fixed outputs, and a second `AUDIOMIX` namespace at the end. Notable details are the commented-out `SAI4` slot and the alias `IMX8MP_CLK_AUDIO_AHB_ROOT = IMX8MP_CLK_AUDIO_ROOT`; integration must respect the separate main CCM and audiomix provider spaces.
