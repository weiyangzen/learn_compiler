# Research: sources/bpf-next/sound/soc/codecs/inno_rk3036.c

Source group: `group-004288-e21ad405429a`
Grouped report: `Docs/researches/groups/group-004288-e21ad405429a_research.md`

## `sources/bpf-next/sound/soc/codecs/inno_rk3036.c`
- **Purpose:** Rockchip RK3036 internal codec driver for playback/headphone output, using MMIO regmap plus a GRF syscon selection step.
- **Important symbols/config:** `struct rk3036_codec_priv` holds base/regmap/clock/device. Custom control `Anti-pop Switch` manipulates paired fields in `INNO_R09`. DAPM models DAC power, VREF/clock supplies, DACs, headphone mixers/PGAs/switches, and outputs. `rk3036_codec_dai_set_fmt()` programs master/slave, format, and inversion; `rk3036_codec_dai_hw_params()` programs sample width and frame width.
- **Dependencies:** Relies on the register definitions in `inno_rk3036.h`, the `rockchip,grf` syscon phandle, and `acodec_pclk`.
- **Integration role:** On platform probe it maps registers, writes GRF `GRF_ACODEC_SEL`, enables the peripheral clock, and registers a single playback DAI (`rk3036-codec-dai`).
- **Risks:** Visible topology is playback-only; there is no capture DAI or route support here. No reg defaults/cache policy are defined, so behavior assumes direct register programming is sufficient. Bias handling only special-cases STANDBY/OFF with precharge/discharge writes.
- **Study notes:** The DAPM graph is small and hardware-specific. The GRF write is essential platform glue, not codec-local state.
