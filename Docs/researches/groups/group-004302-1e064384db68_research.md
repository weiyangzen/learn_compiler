## `sources/bpf-next/sound/soc/codecs/pm4125-sdw.c`
- Purpose: SoundWire slave-side transport driver for PM4125 RX/TX endpoints; sets channel/port maps, regmap defaults, interrupt bridging, and runtime PM for the SDW-attached codec halves.
- Important symbols/config: `pm4125_sdw_{rx,tx}_ch_info`, `pm4125_dpn_prop`, `pm4125_sdw_hw_params()`, `pm4125_regmap_config`, `pm4125_slave_ops`, `pm4125_probe()`. TX side owns the CSR `regmap`; RX side exposes sink ports only.
- Dependencies/integration: depends on `pm4125.h`, SoundWire core, `wcd_*` helpers (`wcd_interrupt_callback`, `wcd_update_status`, `wcd_sdw_component_ops`), DT properties `qcom,{tx,rx}-port-mapping` and `qcom,{tx,rx}-channel-mapping`, then binds into the aggregate codec via component framework.
- Risks: `sconfig.ch_count` starts at `1` before counting active channel bits, so effective channel count semantics should be verified; `GENMASK(..., 0)` for SDW port bitmaps may include port 0 although comments say real codec ports start at 1; missing static mapping is logged but not fatal, so runtime behavior depends heavily on defaults/core mapping.
- Study notes: register access policy is explicit via `{readable,writeable,volatile}_register`; runtime suspend/resume toggles regcache-only mode and syncs on resume, which matters because TX regmap is unavailable until enumeration completes.

## `sources/bpf-next/sound/soc/codecs/pm4125.c`
- Purpose: main ASoC codec driver for PM4125; assembles RX/TX SDW subdevices, registers ALSA controls/DAPM/DAIs, manages micbias/clock/power sequencing, MBHC jack detection, and codec IRQ plumbing.
- Important symbols/config: `struct pm4125_priv`, `pm4125_mbhc_fields`, `pm4125_regmap_irq_chip`, `pm4125_{rx_clk_enable,global_mbias_enable,micbias_control}`, many DAPM event handlers, `pm4125_bind()/unbind()`, DAIs `pm4125-sdw-rx` and `pm4125-sdw-tx`.
- Dependencies/integration: uses `pm4125.h`, SoundWire helpers from `pm4125-sdw.c`, Qualcomm WCD MBHC/common helpers, platform DT phandles `qcom,rx-device` and `qcom,tx-device`, SPMI regmap for reset, runtime PM, regulator bulk enable, and component master/slave binding.
- Risks: heavy sequencing logic is timing-sensitive (`usleep_range`/`msleep` everywhere); `devm_request_threaded_irq()` is paired with manual `free_irq()`, and `devm_regmap_add_irq_chip()` with explicit `devm_regmap_del_irq_chip()`, which deserves lifecycle review; binding depends on TX SDW enumeration completion within 5s; port/connect state is mutated by mixer controls, so wrong userspace routing can alter SDW channel maps.
- Study notes: TX SDW device is treated as the authoritative CSR path; MBHC button/jack/OCP events are converted from regmap IRQs to `wcd_mbhc`; DAPM graph is the real power-state machine and worth reading before tracing audio-path bugs.

## `sources/bpf-next/sound/soc/codecs/pm4125.h`
- Purpose: register map, bit definitions, IRQ IDs, SoundWire port/channel enums, and shared private structures/API prototypes for PM4125 codec and SDW pieces.
- Important symbols/config: analog/digital base addresses, `PM4125_MAX_*` limits, `PM4125_SWRM_CH_MASK()`, `struct pm4125_sdw_priv`, IRQ enum `PM4125_IRQ_*`, RX/TX channel enums, conditional SDW helper prototypes under `CONFIG_SND_SOC_PM4125_SDW`.
- Dependencies/integration: includes SoundWire types plus `wcd-common.h`; this header is the ABI boundary between `pm4125.c` and `pm4125-sdw.c`.
- Risks: array sizing/indexing is subtle because port numbers start at 1 while arrays are mostly 0-based; `port_enable` is sized by channel-ID max rather than port count, so readers must distinguish channel index vs port index carefully.
- Study notes: many event handlers in `pm4125.c` are simple wrappers around these bit masks; understanding this header makes the large DAPM/power code much easier to follow.

## `sources/bpf-next/sound/soc/codecs/rk3308_codec.c`
- Purpose: ASoC driver for Rockchip RK3308 internal codec with up to 8 ADC channels and stereo DAC/headphone/lineout playback.
- Important symbols/config: `struct rk3308_codec_priv`, giant ALSA control table, large DAPM widget/route graph, `rk3308_codec_set_dai_fmt()`, `{adc,dac}_dig_config()`, `rk3308_codec_set_bias_level()`, `rk3308_codec_get_version()`, `rk3308_codec_set_micbias_level()`.
- Dependencies/integration: uses MMIO `regmap`, GRF syscon for chip ID, clocks `hclk/mclk_rx/mclk_tx`, optional reset control, DT property `rockchip,micbias-avdd-percent`, and `rk3308_codec.h` for all register encodings.
- Risks: chip version B is explicitly rejected; master-mode reprogramming deliberately gates ADC digital work to avoid clock glitches, so partial register writes are dangerous; mono/even-channel capture packing is group-based and only enables the first `used_adc_grps`.
- Study notes: comments correct TRM naming mistakes (`ALC`/`AGC` blocks are required even without AGC); initialization fixes undocumented bad reset defaults, especially version C digital gains and HPMIX gain legality.

## `sources/bpf-next/sound/soc/codecs/rk3308_codec.h`
- Purpose: full RK3308 register/bitfield catalog for ADC digital, ALC, ADC analog, DAC digital, and DAC analog blocks.
- Important symbols/config: group-address macros like `RK3308_ADC_{DIG,ANA}_OFFSET(ch)`, DAI format/polarity/word-length masks, analog enable bits, gain/micbias constants, and version-C-specific digital gain defaults.
- Dependencies/integration: consumed directly by `rk3308_codec.c`; establishes the hardware-facing ABI for all regmap operations.
- Risks: several macros in the ALC section reference `RK3308_ALC_CTRL_GEN_SFT`, which is not defined in this header while `RK3308_CTRL_GEN_SFT` is; that is harmless only if unused, but it is a latent compile/maintenance trap.
- Study notes: the header documents grouping semantics clearly: each ADC group controls a stereo pair, which explains the driver’s repeated `grp` loops and channel-count restrictions.

## `sources/bpf-next/sound/soc/codecs/rk3328_codec.c`
- Purpose: simple RK3328 codec driver focused on DAC/headphone playback power sequencing, I2S format setup, and depop/mute handling.
- Important symbols/config: `struct rk3328_codec_priv`, reg defaults, `rk3328_set_dai_fmt()`, `rk3328_codec_{power_on,power_off,open_playback,close_playback}()`, startup/shutdown hooks, `spk-depop-time-ms`, optional `mute` GPIO, GRF writes enabling `i2s_acodec_en`.
- Dependencies/integration: MMIO `regmap`, Rockchip GRF syscon, `mclk`/`pclk`, `rk3328_codec.h`, and ALSA DAI registration via `devm_snd_soc_register_component()`.
- Risks: DAI advertises capture, but visible code only configures playback DAC state; `.startup`/`.shutdown` run playback open/close sequences for any substream; there is no platform remove path to disable prepared clocks, so removal/unbind lifecycle is questionable.
- Study notes: playback sequencing is table-driven (`playback_open_list`, `playback_close_list`), which is the easiest entry point for hardware bring-up or pop-noise debugging.

## `sources/bpf-next/sound/soc/codecs/rk3328_codec.h`
- Purpose: RK3328 codec register map and bit definitions for reset, DAC init, precharge, power, HPMIX, output, and gain control.
- Important symbols/config: register offsets (`CODEC_RESET`..`HPOUT_POP_CTRL`), DAC serial format bits, charge/current masks, DAC/HPMIX/HPOUT enable and mute states, `struct rk3328_reg_msk_val`, and DAI id `RK3328_HIFI`.
- Dependencies/integration: used exclusively by `rk3328_codec.c` to express the power-up/power-down tables and DAI register programming.
- Risks: header is DAC-centric; there are no visible ADC/capture register definitions here, matching the implementation gap in `rk3328_codec.c`.
- Study notes: the register values are pre-shifted constants, so driver code mostly does `regmap_update_bits(..., mask, value)` without extra `FIELD_PREP`.

## `sources/bpf-next/sound/soc/codecs/rk817_codec.c`
- Purpose: ASoC codec driver for RK817 PMIC audio block, covering basic capture/playback DAPM graphs, mixer/volume controls, PLL bring-up, and I2S data-width setup.
- Important symbols/config: `struct rk817_codec_priv`, `rk817_init()`, `rk817_set_component_pll()`, volume controls, virtual `"Playback Mux"` between HP/SPK, `rk817_set_dai_fmt()`, `rk817_hw_params()`, `rk817_digital_mute()`, one DAI `rk817-hifi`.
- Dependencies/integration: relies on parent `rk808` MFD/regmap, `mclk`, DT child node property `rockchip,mic-in-differential`, and register macros coming from the RK817 codec definitions in included platform headers.
- Risks: PLL programming ignores input/output arguments and hardcodes undocumented values; `set_dai_sysclk()` only stores `stereo_sysclk` and visible code never uses it; `set_dai_fmt()` handles master/slave only, not format or polarity; `SNDRV_PCM_FORMAT_S32_LE` is configured as 24-bit data width.
- Study notes: the comment explicitly admits uncertainty versus vendor defaults; this is bring-up-oriented code, so parameterization and clock validation are likely incomplete.

## `sources/bpf-next/sound/soc/codecs/rl6231.c`
- Purpose: shared Realtek helper library for codecs in the RL6231 family; provides clock-divider lookup and PLL coefficient search.
- Important symbols/config: `rl6231_get_pre_div()`, `rl6231_calc_dmic_clk()`, `struct pll_calc_map`, preset PLL table, `find_best_div()`, `rl6231_pll_calc()`, `rl6231_get_clk_info()`.
- Dependencies/integration: uses `regmap`, kernel `gcd()`, and exports helpers for other codec drivers to consume.
- Risks: `rl6231_get_pre_div()` ignores the return value of `regmap_read()` and decodes whatever is left in `val`; `rl6231_calc_dmic_clk()` returns a divider-table index, not the divider itself, so callers must know the table contract; PLL search may return an approximation and logs only with `pr_debug`.
- Study notes: the preset table short-circuits a few common clock pairs before the generic search; `k == -1` is treated specially as a bypass case during PLL result encoding.

## `sources/bpf-next/sound/soc/codecs/rl6231.h`
- Purpose: public API and PLL limit constants for RL6231 shared helpers.
- Important symbols/config: `RL6231_PLL_{INP_MAX,INP_MIN,N_MAX,K_MAX,M_MAX}`, `struct rl6231_pll_code`, and prototypes for DMIC/PLL/clock/pre-divider helpers.
- Dependencies/integration: header-only contract used by RL6231-family codec drivers.
- Risks: none in the header itself beyond the need for callers to respect that helper return values are encoded selections, not always raw divisors/frequencies.
- Study notes: `m_bp` and `k_bp` flags are part of the returned ABI and must be honored when programming hardware PLL registers.

## `sources/bpf-next/sound/soc/codecs/rl6347a.c`
- Purpose: shared low-level I2C register transport for Realtek RL6347A-class codecs using HDA verb-style register encoding.
- Important symbols/config: `rl6347a_hw_write()`, `rl6347a_hw_read()`, index-register handling via `RL6347A_COEF_INDEX`/`RL6347A_PROC_COEF`, special-case handling for `AC_VERB_GET_AMP_GAIN_MUTE`.
- Dependencies/integration: depends on `i2c`, `regmap`-style callback signatures, HDA verb definitions, and `struct rl6347a_priv` index cache from the companion header.
- Risks: index writes recurse through `rl6347a_hw_write()` for `reg <= 0xff`, so reasoning about side effects requires following both paths; cache maintenance updates `index_cache[i].def` opportunistically and only for known cached indices; error handling reports short writes/transfers as `-EIO`.
- Study notes: register/address packing is mixed-width: upper bytes come from the verb register, lower bits may come from the value to satisfy Realtek/HDA wire encoding requirements.

## `sources/bpf-next/sound/soc/codecs/rl6347a.h`
- Purpose: small public interface for RL6347A shared transport helpers and vendor-register encoding.
- Important symbols/config: `VERB_CMD()`, `RL6347A_VENDOR_REGISTERS`, `RL6347A_COEF_INDEX`, `RL6347A_PROC_COEF`, `struct rl6347a_priv`, and read/write helper prototypes.
- Dependencies/integration: depends on `sound/hda_verbs.h`; paired directly with `rl6347a.c`.
- Risks: `struct rl6347a_priv` exposes mutable cache internals (`reg_default *index_cache`), so users of the helper are responsible for allocating and sizing cache storage correctly.
- Study notes: indexed registers are modeled as `reg <= 0xff`, with the helper translating them to vendor verb accesses automatically.

## `sources/bpf-next/sound/soc/codecs/rt-sdw-common.c`
- Purpose: common helper routines for Realtek SoundWire/SDCA codecs, especially indexed register access and jack/button event decoding.
- Important symbols/config: `rt_sdca_index_{write,read,update_bits}()`, `rt_sdca_btn_type()`, `rt_sdca_headset_detect()`, `rt_sdca_button_detect()`.
- Dependencies/integration: uses `regmap`, SoundWire SDCA control address macro `SDW_SDCA_CTL`, ALSA jack button constants, and the numeric control IDs defined in `rt-sdw-common.h`.
- Risks: button-detect path returns `0` on several read failures, which makes transport errors indistinguishable from “no button event”; ownership handoff for HID buffers is best-effort and not error-checked on the final write-back.
- Study notes: button decoding ORs four nibbles together before mapping to `SND_JACK_BTN_*`; headset detection reads `DETECTED_MODE`, maps `0x03` to headphone and `0x05` to headset, then mirrors the detected mode into `SELECTED_MODE`.

## `sources/bpf-next/sound/soc/codecs/rt-sdw-common.h`
- Purpose: public constants and kcontrol-construction macros for Realtek SDCA SoundWire helper code.
- Important symbols/config: SDCA entity numbers (`SDCA_NUM_*`), control IDs (`RT_SDCA_CTL_*`), `struct rt_sdca_dmic_kctrl_priv`, and helper macros `RT_SDCA_PR_VALUE`, `RT_SDCA_FU_CTRL`, `RT_SDCA_EXT_TLV`.
- Dependencies/integration: consumed by codec drivers that build ALSA controls around SDCA FU/DMIC registers and by `rt-sdw-common.c`.
- Risks: the `private_value` macros pack a pointer to a compound-literal struct into `unsigned long`; this is a common ALSA pattern but deserves care if reused outside static control initializers.
- Study notes: the macros standardize control wiring so per-codec drivers can reuse generic get/put/info handlers with per-control register metadata.
