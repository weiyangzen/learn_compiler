## `sources/bpf-next/sound/soc/codecs/wm8958-dsp2.c`
Purpose: WM8958 DSP2 support layer for ASoC. It parses Wolfson `.wfw` firmware images, exposes ALSA mixer controls for DSP algorithms, and starts/stops DSP2 on the appropriate audio interface path.

Important symbols/configuration:
- `wm8958_dsp2_fw()`: validates `"WMFW"` firmware headers, checks target device/core/version, optionally logs metadata, and downloads blocks via `wm8994_bulk_write()`.
- Firmware block tags: `WM_FW_BLOCK_*` define PM/X/Y/Z/I/A/C memory/info block types.
- `wm8958_dsp_start_mbc()`, `wm8958_dsp_start_vss()`, `wm8958_dsp_start_enh_eq()`: load selected firmware, push platform-data tuning arrays, start execution, and insert DSP2 into the data path.
- `wm8958_dsp_apply()`: central state machine that decides whether DSP2 can run on path `0..2`, selects AIF clock source, and stops/starts DSP2 around DAPM power events.
- ALSA control handlers: `wm8958_*_get/put/info`, plus enum setters for platform-provided MBC/VSS/HPF/EQ presets.
- `wm8958_dsp2_init()`: registers mixer controls, kicks off async firmware requests, and builds enum text tables from `wm8994_pdata`.

Dependencies:
- ASoC component/DAPM APIs (`snd_soc_component_*`, `snd_soc_add_component_controls`, `wm8958_aif_ev`).
- WM8994/WM8958 private state and register definitions from `wm8994.h` and `linux/mfd/wm8994/*`.
- Firmware loader (`request_firmware_nowait`) and platform tuning structs in `control->pdata`.

Integration role:
- This is a feature module layered on top of the base WM8994/WM8958 codec driver state.
- It bridges three things: external DSP firmware blobs, board/platform tuning data, and runtime AIF/DAPM power sequencing.
- Per-path enable arrays (`mbc_ena`, `vss_ena`, `hpf1_ena`, `hpf2_ena`, `enh_eq_ena`) are software policy for sharing one DSP2 engine across AIF1DAC1/AIF1DAC2/AIF2DAC.

Risks:
- Firmware block padding looks suspicious: `block_len += block_len % 4` does not truly round up to the next 32-bit boundary for lengths `%4 == 1` or `3`; that can mis-advance parsing.
- `wm8958_dsp2_busy()` does not consider `enh_eq_ena[]`, so exclusivity checks for the single DSP2 engine appear incomplete across AIFs.
- Most register and bulk writes ignore return codes; download/start failures can become silent state skew.
- Firmware pointers are updated under `fw_lock`, but reads/uses in start paths are not visibly synchronized here.

Study notes:
- Trace `wm8958_dsp_apply()` first; it is the operational hub.
- Then map which firmware/tuning arrays feed which register windows: MBC coeffs/cutoffs, combined VSS/MBC regs, VSS HPF regs, enhanced EQ regs.
- The async `*_loaded()` callbacks only validate and stash firmware; real download happens lazily on first enable.

## `sources/bpf-next/sound/soc/codecs/wm8960.c`
Purpose: Full WM8960 codec driver over I2C/regmap, covering control exposure, DAPM graph construction, PLL/sysclk selection, stream hw-params, bias/power sequencing, and device probing.

Important symbols/configuration:
- `struct wm8960_priv`: runtime state for clocks, deemphasis, stream usage, board data, discharge timing, and regulator handles.
- `wm8960_reg_defaults` + `wm8960_regmap`: register cache setup for a write-mostly 2-wire device.
- `wm8960_snd_controls[]`: user-visible ALSA controls for capture/playback volumes, boosts, deemphasis, ALC, 3D, mono mix, etc.
- DAPM objects/routes: `wm8960_dapm_widgets*`, `audio_paths*`, `wm8960_add_widgets()`, with separate topologies for normal `OUT3` vs `capless` mode.
- Clocking helpers: `wm8960_configure_sysclk()`, `wm8960_configure_pll()`, `wm8960_configure_clocking()`, `wm8960_set_pll()`.
- DAI ops: `wm8960_set_dai_fmt`, `wm8960_hw_params`, `wm8960_set_dai_sysclk`, `wm8960_set_dai_pll`, `wm8960_set_dai_clkdiv`.
- Bias handlers: `wm8960_set_bias_level_out3()` and `_capless()` implement different anti-pop/VMID sequences.

Dependencies:
- Linux ASoC, regmap, regulator, clk, I2C, OF, and ACPI APIs.
- Public platform-data struct from `<sound/wm8960.h>`.
- Local register constants/divider macros from `wm8960.h`.

Integration role:
- Main kernel codec component for WM8960, registered through `devm_snd_soc_register_component()`.
- Board integration comes from platform data or DT properties: `wlf,capless`, `wlf,shared-lrclk`, `wlf,gpio-cfg`, `wlf,hp-cfg`.
- The driver coordinates supply enablement, cached register programming, DAI configuration, and DAPM-managed audio routing.

Risks:
- `wm8960_hw_params()` only reconfigures clocking when the opposite stream is idle; capture/playback using different rates or widths rely on symmetric-rate policy and shared state staying coherent.
- `wm8960_configure_pll()` allows “closest greater than expected bclk” fallback, so bit-clock may intentionally overshoot exact requested ratios.
- Probe treats successful `i2c_master_recv()` as proof the device is not WM8960 because registers are not readable on raw I2C; that is device-specific and brittle if bus behavior differs.
- Capless power sequencing depends on cached widget pointers discovered by widget-name string matching.

Study notes:
- The clock solver is the most nontrivial part: it searches divider tables first, then PLL output frequencies.
- `is_stream_in_use[2]` plus `symmetric_rate = 1` explains the shared-clock assumptions.
- Compare `OUT3` and `capless` paths carefully; the same pin is repurposed as mono out or VMID bias source.

## `sources/bpf-next/sound/soc/codecs/wm8960.h`
Purpose: Local WM8960 register map and clock-divider macro header used by the codec driver.

Important symbols/configuration:
- Register addresses `WM8960_LINVOL` through `WM8960_PLL4`.
- Cache/register-space sizing: `WM8960_CACHEREGNUM`.
- Divider/control IDs for `set_clkdiv()`: `WM8960_SYSCLKDIV`, `WM8960_DACDIV`, `WM8960_OPCLKDIV`, `WM8960_DCLKDIV`, `WM8960_TOCLKSEL`.
- Encoded divider values: `WM8960_SYSCLK_DIV_*`, `WM8960_DAC_DIV_*`, `WM8960_DCLK_DIV_*`, `WM8960_OPCLK_DIV_*`.
- Sysclk source selectors: `WM8960_SYSCLK_AUTO`, `WM8960_SYSCLK_PLL`, `WM8960_SYSCLK_MCLK`.

Dependencies:
- Included by `wm8960.c`; complements public ABI/types from `<sound/wm8960.h>`.

Integration role:
- Serves as the driver’s hardware contract for raw register numbers and bitfield encodings used in `snd_soc_component_*`/`regmap_*` writes.

Risks:
- Macros are mostly raw shifts without masks, so callers must preserve unrelated bits manually.
- `WM8960_SYSCLK_*` values are encoded as bit patterns, not plain enums; misuse outside expected register-update paths can be confusing.

Study notes:
- Pair this file with `wm8960_set_dai_clkdiv()`, `wm8960_set_dai_sysclk()`, and `wm8960_configure_clocking()` to see how symbolic divider choices land in registers.

## `sources/bpf-next/sound/soc/codecs/wm8961.c`
Purpose: WM8961 ASoC codec driver implementing register defaults, controls, DAPM routing, clock/sysclk setup, power-event sequencing for headphone/speaker outputs, and I2C probe/registration.

Important symbols/configuration:
- `wm8961_reg_defaults`, `wm8961_regmap`, `wm8961_volatile()`, `wm8961_readable()`: regmap policy and cache defaults.
- `wm8961_hp_event()` and `wm8961_spk_event()`: explicit DAPM event sequences for anti-pop headphone startup/shutdown and speaker amp toggling.
- `wm8961_snd_controls[]`: headphone/speaker/capture/sidetone/deemphasis/high-pass controls.
- DAPM graph: `wm8961_dapm_widgets`, `audio_paths`, including sidetone muxes and a `CLK_DSP` supply dependency.
- Stream configuration: `wm8961_hw_params()` selects nearest sample-rate filter preset, `CLK_SYS_RATE`, word length, and DAC slope for low rates.
- DAI ops: `wm8961_set_sysclk`, `wm8961_set_fmt`, `wm8961_set_tristate`, `wm8961_mute`, `wm8961_set_clkdiv`.
- Probe path: validates chip ID/revision, resets hardware, then registers the component.

Dependencies:
- Linux ASoC, regmap, I2C, delay/sleep helpers.
- Local register/bitfield definitions from `wm8961.h`.

Integration role:
- Self-contained codec component with no visible firmware loading or external platform-data parsing in this subset.
- Uses regmap-backed component registration and exposes playback/capture DAIs named `wm8961-hifi`.
- Bias handling is simpler than WM8960 because the comments note no bypass paths and direct bias changes are acceptable.

Risks:
- `wm8961_hw_params()` requires `sysclk` to be set first and rejects configurations where DAC needs `<64*fs` or ADC needs `<256*fs`; machine drivers must program clocks in the right order.
- Headphone bring-up polls DC servo completion with a fixed 500 ms timeout; failures only log and continue.
- `wm8961_mute()` always sleeps 17 ms before writing mute state, which may matter for latency-sensitive paths.
- Format support only advertises up to 24-bit samples even though word-length handling accepts 32-bit in `hw_params()`; the DAI format mask intentionally excludes 32-bit.

Study notes:
- Follow the DAPM event handlers together with `WM8961_ANALOGUE_HP_0`, `WM8961_CHARGE_PUMP_1`, and `WM8961_DC_SERVO_1` definitions in the header; that is the hardware-specific heart of the driver.
- The driver defaults to automatic clocking mode by clearing `WM8961_MANUAL_MODE` in probe.

## `sources/bpf-next/sound/soc/codecs/wm8961.h`
Purpose: Dense WM8961 register/bitfield definition header for the codec driver.

Important symbols/configuration:
- Register addresses from `WM8961_LEFT_INPUT_VOLUME` through `WM8961_GENERAL_TEST_1`.
- Public divider IDs/constants used by DAI clock-div APIs: `WM8961_BCLK`, `WM8961_LRCLK`, and `WM8961_BCLK_DIV_*`.
- Per-register masks/shifts/widths for almost every bitfield: clocking, interface format, DAC/ADC controls, anti-pop, DC servo, charge pump, sidetone, class-D amp, write sequencer, and device ID/revision fields.

Dependencies:
- Includes `<sound/soc.h>`.
- Consumed directly by `wm8961.c` for all register programming and bit manipulation.

Integration role:
- Defines the ABI between driver logic and silicon register layout.
- Enables readable bitwise updates instead of hard-coded numeric literals in the C driver.

Risks:
- Some macro names are reused for left/right or shared update bits (`WM8961_IPVU`, `WM8961_OUT1VU`, `WM8961_DACVU`, `WM8961_ADCVU`), which is convenient but easy to misread when debugging.
- The header is large and largely auto-generated in style; correctness of mask/shift pairing is critical because higher-level code assumes them blindly.

Study notes:
- Best read alongside the event and hw_params paths in `wm8961.c`.
- For quick orientation, prioritize fields used in active logic: `WM8961_MCLKDIV`, `WM8961_WL_MASK`, `WM8961_SAMPLE_RATE_MASK`, `WM8961_CLK_SYS_RATE_MASK`, headphone anti-pop bits, and DC-servo trigger/status bits.
