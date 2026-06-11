## `sources/bpf-next/sound/soc/codecs/rt5682-sdw.c`
Purpose: SoundWire transport/bus-facing layer for the RT5682 ASoC codec. It adapts the common codec core to an `sdw_slave`, provides an indirect regmap over SoundWire vendor registers, exposes the SoundWire DAI, and owns SoundWire-specific init, stream attachment, interrupt, and PM sequencing.

Important symbols/configuration:
- `rt5682_sdw_read` / `rt5682_sdw_write`: indirect 16-bit register access tunneled through SoundWire control registers `0x3000/0x3001/0x3004/0x3005/0x3008`.
- `rt5682_sdw_indirect_regmap`: logical codec regmap layered on top of the SoundWire regmap; reuses common tables/functions from `rt5682.c`/`rt5682.h`.
- `rt5682_sdw_hw_params` / `rt5682_sdw_hw_free`: bind ALSA substreams to SoundWire streams with `sdw_stream_add_slave` / `sdw_stream_remove_slave`; also program `RT5682_SDW_REF_CLK` and ADC/DAC OSR fields based on sample rate.
- `rt5682_dai[]`: registers three DAIs, but only `rt5682-sdw` uses `rt5682_sdw_ops`; AIF1/AIF2 reuse common ops from `rt5682.c`.
- `rt5682_io_init`: first hardware bring-up path. Verifies `RT5682_DEVICE_ID == DEVICE_ID`, runs `rt5682_calibrate`, applies patch/default analog and PLL2/SDW setup, enables jack detect, then marks `hw_init/first_hw_init`.
- `rt5682_read_prop`: advertises SoundWire topology: source port bitmap `0x4`, sink port bitmap `0x2`, simple channel prepare state machine, wake capability, parity quirk.
- `rt5682_clock_config` / `rt5682_bus_config`: derive register value from `params.curr_dr_freq >> 1` and program SDW registers `0xe0` and `0xf0`.

Dependencies/integration role:
- Depends heavily on common codec state/helpers in `struct rt5682_priv`, `rt5682_apply_patch_list`, `rt5682_calibrate`, `rt5682_get_ldo1`, `rt5682_soc_component_dev`, and the readable/volatile register filters from the core driver.
- Integrates with ALSA SoC (`snd_soc_*`), SoundWire core (`sdw_*`, `snd_sdw_params_to_config`), regmap, runtime PM, delayed work for jack detection, and Linux device-managed allocation/registration.
- Runtime PM comments show this layer intentionally delays “active” state until enumeration completes to avoid ASoC `pm_runtime_get_sync()` races.

Risks:
- `rt5682_sdw_read`/`write` ignore `regmap_*` return codes; failures silently produce stale or partial data.
- Sample-rate switch in `rt5682_sdw_hw_params` is closed over known rates; unsupported rates return `-EINVAL` after a slave may already have been added unless caller unwinds through `hw_free`.
- `rt5682_io_init` contains long ordered magic register programming with minimal symbolic explanation; fragile for bring-up/debugging.
- Suspend/resume ordering is subtle: interrupt masking, `disable_irq` flag, `unattach_request`, regcache state, and `initialization_complete` timeout all must line up.
- `rt5682_sdw_readable_register` only exposes a tiny set of direct SDW-side addresses; all codec-space access relies on the indirect regmap path.

Study notes:
- Read this together with `rt5682_probe` in the core file: component probe waits on `slave->initialization_complete`, while this file owns actual hardware enumeration init.
- The SoundWire DAI is not a standalone datapath; it feeds the common DAPM graph via `"SDWRX"`/`"SDWTX"` widgets defined in `rt5682.c`.
- `first_hw_init` means “has ever been initialized”; later attaches use regcache sync/reinit instead of full cold programming.

## `sources/bpf-next/sound/soc/codecs/rt5682.c`
Purpose: Main RT5682 codec implementation shared across bus types. It defines register defaults, readable/volatile policies, controls, DAPM graph, DAI ops, PLL/sysclk programming, jack/button detection, calibration, suspend/resume, and optional common-clock exported clocks.

Important symbols/configuration:
- Static data tables:
  - `patch_list[]`: post-reset vendor tuning applied by `rt5682_apply_patch_list`.
  - `rt5682_reg[]`: large register default table used for regcache initialization.
  - `rt5682_supply_names[]`: regulator names exported for bus-specific frontends.
- Register policy helpers:
  - `rt5682_volatile_register`, `rt5682_readable_register` drive regmap filtering and caching.
- Audio topology/control:
  - `rt5682_snd_controls[]` exposes playback/capture gain and boost controls.
  - Large `rt5682_dapm_widgets[]` and `rt5682_dapm_routes[]` define analog/digital path composition, ASRC supplies, SDW endpoints, headphone amp path, DMIC, and clock dependencies.
- Clocking and format:
  - `rt5682_hw_params`, `rt5682_set_dai_fmt`, `rt5682_set_tdm_slot`, `rt5682_set_bclk1_ratio`, `rt5682_set_bclk2_ratio`.
  - `rt5682_set_component_sysclk` and `rt5682_set_component_pll` program GLB_CLK / PLL1 / PLL2; PLL2 is modeled as front/back PLL stages using `rl6231_pll_calc`.
  - `rt5682_sel_asrc_clk_src` selects ASRC source per filter.
- Jack/button handling:
  - `rt5682_headset_detect`, `rt5682_button_detect`, `rt5682_enable_push_button_irq`, `rt5682_set_jack_detect`, `rt5682_jack_detect_handler`.
  - Detection logic uses combo-jack registers, delayed work, DAPM pin state, and reports `SND_JACK_*` plus button bits.
- Lifecycle:
  - `rt5682_probe` links `component`, waits for SoundWire init when applicable, then disables forced pins.
  - `rt5682_suspend`/`resume` handle non-SDW cache/IRQ/jack state transitions.
  - `rt5682_calibrate` performs headphone calibration via a scripted register sequence and polling loop.
- `CONFIG_COMMON_CLK` block:
  - exposes DAI-derived clocks through `clk_hw` ops for WCLK/BCLK.
  - `rt5682_register_dai_clks` registers clock providers from DT/clkdev names.

Dependencies/integration role:
- Central dependency hub for bus-specific wrappers; `rt5682-sdw.c` reuses this file’s exported ops, component driver, patching, calibration, register tables, and helper APIs.
- Uses ALSA SoC core extensively: component ops, DAPM power graph, jack reporting, DAI ops, TLV controls.
- Uses Realtek helper `rl6231_get_clk_info` / `rl6231_pll_calc` for divider and PLL coding.
- Device properties parsed by `rt5682_parse_dt` influence DMIC pins/timing, jack source, and optional clock-output names.
- Common-clock support effectively turns the codec into a clock provider when AIF1 master mode is used.

Risks:
- Many hardware sequences are magic-value heavy (`patch_list`, calibration, headphone/jack setup) with limited inline rationale.
- `rt5682_calibrate` logs via `rt5682->component->dev`; if calibration is called before `component` is set, that path is risky. In the provided code, SDW bring-up calls calibration before component probe, so successful calibration implicitly depends on not hitting the failure log path.
- Jack detection mixes delayed work, PM state, DAPM pin status, and mutable `jack_type`; race avoidance relies on `calibrate_mutex` and bus-specific IRQ gating.
- `rt5682_div_sel` returns `0` on too-low `sysclk`, which is also a valid divider index; callers do not distinguish “errorish fallback” from a legitimate divider.
- `rt5682_hw_params` uses `RT5682_I2S2_DL_24` for 32-bit width on AIF2; that may be intentional hardware encoding, but it is non-obvious and worth validating against datasheet behavior.
- DAPM graph includes both classic I2S and SoundWire endpoints; understanding active paths requires tracking mux state plus `is_sdw`.

Study notes:
- This file is best read in layers: register policy/defaults, control/DAPM graph, DAI/clock programming, then jack/PM paths.
- SoundWire support is embedded into the common graph instead of split out; `"SDWRX"` and `"SDWTX"` route into the same DAC/ADC structure as I2S.
- The exported APIs (`rt5682_soc_component_dev`, `rt5682_aif*_dai_ops`, `rt5682_parse_dt`, `rt5682_get_ldo1`, `rt5682_register_dai_clks`) indicate intended reuse by multiple transport-specific probe files.

## `sources/bpf-next/sound/soc/codecs/rt5682.h`
Purpose: Internal private header for the RT5682 codec driver. It defines the codec register map, bitfields, protocol-specific constants, runtime-private state, and the cross-file interface between common codec logic and bus-specific frontends.

Important symbols/configuration:
- Register address map: `RT5682_RESET` through `RT5682_I2C_MODE`, including analog, digital, PLL, jack detect, calibration, EQ/DRC, and SoundWire reference clock registers.
- Bitfield macros: extensive masks/shifts/constants for volume, clock selection, TDM/I2S format, DAPM power bits, jack detect, IRQs, GPIO muxing, PLL programming, and SoundWire ref clock/sample-rate encodings.
- Constants:
  - `DEVICE_ID 0x6530`
  - `RT5682_PROBE_TIMEOUT 5000`
  - `RT5682_STEREO_RATES` and `RT5682_FORMATS`
  - enums for sysclk source, PLL source/index, AIF IDs, filter mask, ASRC clock selectors.
- `struct rt5682_priv`: shared driver state for both I2C/SPI-style and SoundWire modes, including regmaps, jack work items, PM/IRQ flags, bus params, clock state, PLL state, and optional `clk_hw` array under `CONFIG_COMMON_CLK`.
- Exported interfaces: declarations for patching, calibration, reset, DT parsing, LDO1 GPIO acquisition, DAI clock registration, register tables, DAI ops, and the component driver.

Dependencies/integration role:
- Includes public ABI-facing `<sound/rt5682.h>` plus Linux regulator/GPIO/clk/SoundWire headers.
- Supplies the symbolic contract used by both `rt5682.c` and `rt5682-sdw.c`; nearly every register access in those files is mediated through these macros.
- `struct rt5682_priv` is the shared object stored in `dev_set_drvdata` and passed across regmap, ASoC component, SoundWire, and clk callbacks.

Risks:
- This header is a single dense source of truth; macro mistakes or datasheet drift propagate widely and are hard to audit.
- Some declarations imply broader support than is visible here, e.g. `rt5682_register_component()` is declared but not defined in the provided subset.
- The struct blends transport-agnostic and transport-specific state (`i2c_dev`, `sdw_regmap`, `slave`, `params`, common clocks), so lifecycle assumptions must be checked carefully in each frontend.

Study notes:
- For code reading, treat this file as the register/datasheet index first and the software object model second.
- The SoundWire-specific fields and `RT5682_SDW_REF_*` macros explain why the SDW file can reuse most common code while only replacing bus access and stream setup.
- The AIF/PLL/sysclk enums are used as array indexes in `struct rt5682_priv`; misreading those index conventions will make the control flow in `rt5682.c` harder to follow.
