# Research: sources/bpf-next/sound/soc/fsl/fsl_mqs.c

Source group: `group-004353-e05e800aaf80`
Grouped report: `Docs/researches/groups/group-004353-e05e800aaf80_research.md`

## `sources/bpf-next/sound/soc/fsl/fsl_mqs.c`
- Purpose: minimal ASoC playback driver for MQS output, with SoC-specific control-register backends in dedicated MMIO space, GPR/syscon, or SCMI system-manager space.
- Important symbols/config: `fsl_mqs_soc_data` abstracts register location/bit layout; `fsl_mqs_sm_read/write()` adapt SCMI-controlled settings into regmap; `fsl_mqs_hw_params()` derives divider/oversample settings from `mclk`; startup/shutdown only toggle the enable bit.
- Dependencies/integration: integrates as a simple component/DAI, depends on `mclk` and sometimes `core` clock, and may use syscon or SCMI instead of direct MMIO. OF match data selects the control path and bit layout.
- Risks/study notes: if divider calculation fails, the driver logs an error but still returns success from `hw_params()`, so misconfigured playback can proceed; runtime PM callbacks unconditionally toggle `ipg` even though it is only acquired for `TYPE_REG_OWN`, which is a visible hazard for GPR/SM-backed variants; no explicit sample-format flexibility beyond stereo `S16_LE`.
