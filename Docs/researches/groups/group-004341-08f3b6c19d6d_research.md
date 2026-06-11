## `sources/bpf-next/sound/soc/codecs/wm8962.h`

- Purpose: hardware register/bitfield header for the WM8962 ASoC codec; it defines the raw programming interface rather than driver logic.
- Important symbols/configuration: `WM8962_SYSCLK_*` and `WM8962_FLL_*` clock-source IDs; a very large register map spanning analog controls, mixers, PLL/FLL, GPIO/IRQ, DSP2 memories, write sequencer RAM, EQ/DRC/retune coefficient banks; `WM8962_REGISTER_COUNT` is `1138` and `WM8962_MAX_REGISTER` is `0x5293`.
- Dependencies: includes `<asm/types.h>` and `<sound/soc.h>`; the exported prototype `wm8962_mic_detect(struct snd_soc_component *, struct snd_soc_jack *)` depends on ASoC types.
- Integration role: this header is the bus-visible ABI for WM8962 programming. Driver code can use the register addresses plus `*_MASK`/`*_SHIFT` macros to build regmap/component writes, and board/jack code can use `wm8962_mic_detect()`.
- Risks: the macro surface is huge and easy to misuse; several macro names are intentionally redefined identically across registers, which is legal but makes grep/review noisy; any drift from the underlying datasheet/register generator would be hard to detect and would break hardware programming badly.
- Study notes: notable address regions are write sequencer RAM at `0x1000-0x11FF`, DSP2 instruction/address/data/coefficient RAM at `0x2000-0x3C00`, and retune/soundstage/HDBASS/VSS coefficient blocks starting at `0x4000`.

## `sources/bpf-next/sound/soc/codecs/wm8971.c`

- Purpose: full WM8971 I2C/regmap ASoC codec driver, covering controls, DAPM routing, clock/rate setup, mute handling, probe/reset, and bias/power sequencing.
- Important symbols/configuration: `struct wm8971_priv` stores `sysclk`, delayed `charge_work`, and `regmap`; `wm8971_reg_defaults[]` is the software cache for an unreadable 2-wire register space; `coeff_div[]` plus `get_coeff()` map supported `MCLK`/sample-rate pairs into `SRATE` settings; DAI ops are `set_sysclk`, `set_fmt`, `hw_params`, and `mute_stream`; regmap uses 7-bit registers, 9-bit values, `REGCACHE_MAPLE`.
- Dependencies: Linux I2C/regmap/workqueue/module APIs and ALSA SoC core; register IDs come from `wm8971.h`.
- Integration role: registers one `wm8971-hifi` DAI and exposes ALSA mixer controls plus a DAPM graph for line/PGA/ADC/DAC/output routing. Machine drivers must supply a supported sysclk and DAI format.
- Risks: the DAPM graph has visible inconsistencies: widget `"Mono Out 1"` is routed as `"Mono Out"`, output widget `"MONO"` is routed as `"MONO1"`, and routes reference `"Differential Mux"` without a corresponding widget, so some paths look disconnected in the visible code; `wm8971_pcm_hw_params()` succeeds even if `get_coeff()` fails, leaving `SRATE` unchanged for unsupported `sysclk`/rate combinations; 32-bit widths are handled in code but not advertised in `WM8971_FORMATS`.
- Study notes: bias handling is the most stateful part. OFF->STANDBY syncs the register cache, forces VMID to 5k for fast capacitor charging, then delayed work relaxes it to 500k after 1 second; probe also sets the hardware “update” bits on multiple volume registers immediately after reset.

## `sources/bpf-next/sound/soc/codecs/wm8971.h`

- Purpose: compact WM8971 register-address header shared by the driver.
- Important symbols/configuration: register IDs from `WM8971_LINVOL` (`0x00`) through `WM8971_MOUTV` (`0x2A`), plus `WM8971_SYSCLK` as the DAI clock ID.
- Dependencies: none in the header itself.
- Integration role: provides the symbolic register map consumed by `wm8971.c`; the visible range matches that driver’s `WM8971_REG_COUNT`/regmap limit.
- Risks: this file exposes only addresses, not bit masks, so companion C code relies on literal bit patterns for most programming; that makes address definitions here and bit encodings in C easy to drift apart.
- Study notes: the register space is small enough for a simple cached 7-bit/9-bit regmap and mostly covers classic analog codec blocks: input/output volume, interface/rate, power, ADC path, mixers, and mono output.

## `sources/bpf-next/sound/soc/codecs/wm8974.c`

- Purpose: WM8974 I2C/regmap ASoC driver with codec controls, mono/speaker DAPM topology, PLL/divider management, stream parameter setup, and bias sequencing.
- Important symbols/configuration: `struct wm8974_priv` stores `mclk` and `fs`; `pll_factors()` computes `pre_div`, `n`, and `k` for the hardware PLL; `wm8974_set_dai_pll()`, `wm8974_set_dai_clkdiv()`, `wm8974_get_mclkdiv()`, and `wm8974_update_clocks()` select direct-MCLK vs PLL-assisted 256fs clocking; controls use TLV dB scales; regmap is 7-bit/9-bit with `REGCACHE_FLAT`.
- Dependencies: Linux I2C/regmap/PM/module APIs and ALSA SoC/TLV APIs; register and divider constants come from `wm8974.h`.
- Integration role: registers `wm8974-hifi` as an I2C codec driver with both I2C ID and OF match (`"wlf,wm8974"`). Machine code is expected to supply MCLK, call DAI format/clock hooks, and connect the mono speaker/capture widgets.
- Risks: `pll_factors()` only emits a warning when `N` is outside the recommended range and still programs the PLL; `wm8974_update_clocks()` silently switches between direct MCLK and PLL-derived clocking based on divider fit, which can make odd clock trees harder to reason about; one visible control conflict stands out because both `"High Pass Filter Switch"` and `"ADC 128x Oversampling Switch"` use `WM8974_ADC` bit 8.
- Study notes: the codec is modeled as mono-centric in DAPM (`Speaker Mixer`, `Mono Mixer`, single `DAC`/`ADC`), yet the DAI still advertises up to 2 channels; sample-rate handling is limited to `8k-48k`, and `symmetric_rate = 1` requires playback/capture rate alignment.

## `sources/bpf-next/sound/soc/codecs/wm8974.h`

- Purpose: register and divider definition header for WM8974.
- Important symbols/configuration: register IDs from `WM8974_RESET` through `WM8974_MONOMIX`; divider selector IDs `WM8974_OPCLKDIV`, `WM8974_MCLKDIV`, `WM8974_BCLKDIV`; pre-encoded divider values like `WM8974_MCLKDIV_1_5` and `WM8974_BCLKDIV_16`; `WM8974_CACHEREGNUM` is `57`.
- Dependencies: none in the header itself.
- Integration role: this is the symbolic hardware ABI used by `wm8974.c` for raw register access and externally visible clock-divider choices; the maximum register aligns with the regmap limit in the driver.
- Risks: divider macros are already bit-shifted encodings, not abstract ratios, so they are easy to misuse outside masked register writes; most registers have no field masks here, pushing semantic details into magic constants in the C file; `WM8974_CACHEREGNUM` looks legacy and is not referenced in the visible driver.
- Study notes: the divider constants map directly onto the masked writes in `wm8974_set_dai_clkdiv()`, which is why the driver ORs them straight into `GPIO`/`CLOCK` register values.
