# Research: sources/bpf-next/sound/soc/fsl/fsl_ssi.c

Source group: `group-004354-abb774fee75a`
Grouped report: `Docs/researches/groups/group-004354-abb774fee75a_research.md`

## `sources/bpf-next/sound/soc/fsl/fsl_ssi.c`
- Purpose: Freescale SSI ASoC driver supporting I2S/Left-J/DSP/AC97, DMA or FIQ-based transport, synchronous/asynchronous operation, TDM, and older i.MX/MPC8610 variants.
- Important symbols/config:
  - `struct fsl_ssi` centralizes DAI format, cached register values, clock handles, DMA/FIQ mode, FIFO configuration, SoC flags, debug stats, AC97 helpers.
  - Regmap access policy is explicit via `fsl_ssi_readable_reg()`, `volatile_reg()`, `precious_reg()`, `writeable_reg()`.
  - Cached enable/disable model: `fsl_ssi_setup_regvals()`, `fsl_ssi_config_enable()`, `fsl_ssi_config_disable()`.
  - Clocking/format path: `_fsl_ssi_set_dai_fmt()`, `fsl_ssi_set_bclk()`, `fsl_ssi_hw_params()`, `fsl_ssi_set_dai_tdm_slot()`.
  - AC97-specific path includes `fsl_ssi_setup_ac97()`, `fsl_ssi_ac97_read/write()`, `snd_ac97_bus_ops`.
  - DT probe logic selects synchronous mode, DMA vs FIQ, FIFO depth, dual/multi FIFO scripts, and legacy card/autoprobe behavior.
- Dependencies:
  - ALSA SoC, AC97 core, regmap, device tree, DMA/FIQ-backed i.MX PCM helpers, debugfs helper file.
- Integration role:
  - Registers one SSI DAI per device, optionally AC97-flavored.
  - On i.MX, initializes either DMA or FIQ transport; on AC97 or older bindings, it may also register a secondary platform device to trigger machine/codec binding.
- Risks:
  - Shared-register and synchronous-mode handling is subtle; the code carefully excludes bits needed by the opposite stream, but this is an easy area for regressions.
  - Some SoCs are “offline-config only”; reconfiguration while active is unsafe and baked into control flow.
  - AC97 operations rely on fixed delays instead of hardware-ready polling, matching comments about hardware limitations.
  - FIQ mode exists specifically to work around AC97/DMA shortcomings on some boards.
- Study notes:
  - The file is split between generic SSI transport logic and platform/DT glue; read `fsl_ssi_probe_from_dt()` early to understand which branches matter for a given compatible.
