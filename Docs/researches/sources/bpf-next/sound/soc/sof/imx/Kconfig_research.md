# Research: sources/bpf-next/sound/soc/sof/imx/Kconfig

Source group: `group-004387-aae7c4141c5b`
Grouped report: `Docs/researches/groups/group-004387-aae7c4141c5b_research.md`

## `sources/bpf-next/sound/soc/sof/imx/Kconfig`
- Purpose: Kconfig for NXP i.MX SOF support over Device Tree enumeration.
- Important configuration: hidden `SND_SOC_SOF_IMX_COMMON` selects SOF core, OF device support, IPC3, Xtensa, and compress; user-facing targets are `SND_SOC_SOF_IMX8` and `SND_SOC_SOF_IMX9`.
- Dependencies: `SND_SOC_SOF_OF`, ARM64/COMPILE_TEST, and platform-specific prerequisites such as `IMX_DSP`, `IMX_SCU`, `IMX_SCMI_LMM_DRV`.
- Integration role: controls whether `imx-common.o`, `imx8.o`, and `imx9.o` build.
- Risks/study notes: only IPC3 is selected here; OF enumeration is mandatory.
