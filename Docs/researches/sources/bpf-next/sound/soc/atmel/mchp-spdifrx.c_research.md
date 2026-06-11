# Research: sources/bpf-next/sound/soc/atmel/mchp-spdifrx.c

Source group: `group-004267-0dc039a099ea`
Grouped report: `Docs/researches/groups/group-004267-0dc039a099ea_research.md`

## `sources/bpf-next/sound/soc/atmel/mchp-spdifrx.c`
- Purpose: capture-only S/PDIF receiver driver with DMA audio streaming plus IEC958 control surfaces for channel status, user data, lock/bad-format/signal state, and detected sample rate.
- Important symbols: `struct mchp_spdifrx_mixer_control` caches per-channel status/user data; interrupt handler populates those caches on `BLOCKEND` and `CSC(ch)`; `hw_params` programs endianness/data width and constrains `gclk` minimum rate to `rate * 12 * 64 + 1`.
- Dependencies/integration: platform + OF driver using `regmap`, runtime PM, DMAengine PCM, and ALSA mixer controls created in DAI probe; control getters use completions and runtime PM to either wait for fresh IRQ-backed metadata or read cached registers directly.
- Risks: visible typo `GENAMSK` in `SPDIFRX_MR_VBMODE_MASK` would not compile as shown; DAI format bitmap advertises `SNDRV_PCM_FMTBIT_U16_BE`, but `hw_params()` only handles signed 16-bit big-endian; several control `.get` callbacks return change booleans instead of plain `0`, which is unusual for ALSA control getters.
- Study notes: the driver distinguishes “clocks enabled” from “receiver triggered,” because some status bits are unreliable unless RX is actively enabled; that distinction explains repeated `dev->trigger_enabled` checks in control paths.
