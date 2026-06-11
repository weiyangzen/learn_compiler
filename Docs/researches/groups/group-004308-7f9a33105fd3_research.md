## `sources/bpf-next/sound/soc/codecs/rt5645.h`
Purpose: shared register/bitfield map for the RT5645 codec family, with some RT5650-specific aliases mixed in. It is the low-level contract used by the codec implementation to program mixer paths, clocks, PLL/ASRC, GPIO/jack-detect, depop, EQ/DRC, and private-register windows.

Important symbols/configuration:
- Register address namespace is exhaustive: top-level registers (`RT5645_*`) plus private-register indices accessed through `RT5645_PRIV_INDEX` / `RT5645_PRIV_DATA`.
- Bitfield macros are organized by register block and expose masks/shifts plus symbolic values for mux selections, power gates, clock source selection, DMIC routing, jack detection, depop, EQ/ANC/DRC, etc.
- Public enums define clock sources (`RT5645_SCLK_S_*`, `RT5645_PLL1_S_*`), AIF ids, DMIC pin routing, codec variant type, and ASRC filter mask bits.
- Exported integration points are only prototypes:
  - `rt5645_sel_asrc_clk_src(...)`
  - `rt5645_set_jack_detect(...)`
  - `rt5645_components(...)`

Dependencies/integration role:
- Depends on ASoC core types (`struct snd_soc_component`, `struct snd_soc_jack`) and `struct device` through the exported function prototypes.
- Intended to be included by the RT5645/RT5650 codec driver source; this file itself contains no executable logic.

Risks:
- Large macro surface makes misuse easy; correctness depends on matching mask/shift/value triples exactly.
- Variant mixing is explicit (`RT5650_*` names inside an `rt5645.h` header), so callers must know which symbols are valid for which silicon.
- A few comments/register group labels appear easy to desynchronize from actual macros; any refactor should cross-check against datasheet and implementation rather than comments alone.

Study notes:
- Read this as a hardware programming map, not an API header.
- The most important clusters for understanding driver behavior are power (`PWR_*`), serial format/clock (`I2S*`, `ADDA_CLK*`, `GLB_CLK`, `PLL_CTRL*`, `ASRC_*`), mixer routing (`*_MIXER`), and jack/IRQ/GPIO control.

## `sources/bpf-next/sound/soc/codecs/rt5651.c`
Purpose: full ASoC component + I2C transport driver for the RT5651 codec. It defines register defaults/patching, ALSA controls, DAPM graph, DAI clocking/format callbacks, headset/button detection, power sequencing, suspend/resume, and I2C probe/registration.

Important symbols/configuration:
- Regmap setup:
  - Private-register window is exposed through `rt5651_ranges[]` using `RT5651_PRIV_INDEX` / `RT5651_PRIV_DATA`.
  - `init_list[]` applies one private-register patch after reset.
  - `rt5651_reg[]` seeds the register cache with hardware defaults.
  - `rt5651_volatile_register()` and `rt5651_readable_register()` explicitly whitelist register behavior.
- ALSA user controls:
  - TLV scales define analog/digital gain ranges.
  - `rt5651_snd_controls[]` exposes HP/OUT playback volume, DAC/ADC gain, boost gain, ASRC toggles, and IF2 data swapping.
- Audio routing:
  - Large static DAPM widget and route tables model analog inputs, DMIC, record mixers, ADC muxes, IF1/IF2 paths, DAC mixers, output mixers, HP/LOUT switches, PDM outputs, and ASRC supply dependencies.
- Clocking:
  - `rt5651_hw_params()` derives LRCK/BCLK and programs sample width plus pre-divider.
  - `rt5651_set_dai_fmt()` configures master/slave, clock inversion, and frame format per AIF.
  - `rt5651_set_dai_sysclk()` switches system clock source and powers PLL when needed.
  - `rt5651_set_dai_pll()` uses `rl6231_pll_calc()` to program PLL M/N/K codes.
- Power and analog sequencing:
  - `rt5651_set_bias_level()` handles OFF/STANDBY/PREPARE transitions.
  - `rt5651_amp_power_event()`, `rt5651_hp_event()`, `rt5651_hp_post_event()` implement depop and headphone bring-up timing.
  - `rt5651_bst{1,2,3}_event()` toggle boost op-amp secondary power bits around widget power events.
- Jack/button detection:
  - Internal or GPIO-based jack-detect via `rt5651_enable_jack_detect()`.
  - Over-current detection on micbias is repurposed to distinguish headset vs headphone and to detect button presses.
  - Workqueue-based state machine:
    - `jack_detect_work` handles insert/remove/OVCD IRQ transitions.
    - `bp_work` polls until button release to debounce and avoid unplug false positives.
- Probe and PM:
  - `rt5651_apply_properties()` reads firmware/device properties for differential input, DMIC enable, jack-detect source/polarity, and OVCD tuning.
  - `rt5651_i2c_probe()` allocates state, builds regmap, verifies device ID, resets hardware, applies patch, requests IRQ, and registers the component.
  - PM hooks switch regcache to cache-only during suspend and sync on resume.

Dependencies/integration role:
- Core dependencies are Linux regmap/I2C/IRQ/workqueue APIs, ASoC core/DAPM/jack APIs, GPIO descriptors, firmware property helpers, and `rl6231` helper routines for clock division, DMIC clock selection, and PLL calculation.
- Integrates as an ASoC codec component with two DAIs (`rt5651-aif1`, `rt5651-aif2`) and optional jack-detect IRQ handling.
- Device-tree/ACPI/I2C match tables expose the driver to platform enumeration.

Risks:
- Hardware sequencing is timing-sensitive; headphone depop, charge pump, and mute transitions rely on ordered writes plus sleeps.
- Button/jack logic depends on over-current behavior that the code itself calls imperfect; false positives/negatives are mitigated by repeated polling, not eliminated.
- `rt5651_hw_params()` computes `bclk_ms` but only programs it for AIF2 via a mask that also covers BCLK mode; AIF1 path lacks equivalent handling in this excerpt.
- IRQ-driven jack detect assumes valid `irq`; probe tolerates IRQ request failure by storing `-ENXIO`, so later jack-detect users must only enable it when actually wired.
- Property parsing is intentionally deferred to component probe; moving it back to bus probe would break platform-added properties.

Study notes:
- Start with `soc_component_dev_rt5651`, then trace into `rt5651_dai_ops`, DAPM widgets/routes, and jack-detect helpers.
- The clearest behavioral hotspots are `rt5651_set_bias_level()`, `rt5651_hp_event()`, and the `rt5651_jack_detect_work()` / `rt5651_button_press_work()` pair.
- Many route/control names map directly to bitfield names in `rt5651.h`, so the header is required context.

## `sources/bpf-next/sound/soc/codecs/rt5651.h`
Purpose: register definition header for the RT5651 codec driver. It provides the symbolic register addresses, bit masks/shifts, enum ids, and the private driver state structure consumed by `rt5651.c`.

Important symbols/configuration:
- Register map coverage includes output/input controls, ADC/DAC/DMIC blocks, mixers, power, private-register window, I2S/TDM formatting, PLL/ASRC tracking, depop/charge pump, EQ/ALC, jack/IRQ/GPIO, and dummy registers.
- Private-register index constants define the alternate address space accessed through `RT5651_PRIV_INDEX` / `RT5651_PRIV_DATA`.
- Bitfield macros are heavily normalized: `*_MASK`, `*_SFT`, and symbolic values for mux options and enable states.
- Public enums define:
  - system clock source (`RT5651_SCLK_S_*`)
  - PLL input source (`RT5651_PLL1_S_*`)
  - DAI ids (`RT5651_AIF1`, `RT5651_AIF2`, `RT5651_AIFS`)
  - wind-noise detector state
- `struct rt5651_priv` is the driver’s central runtime state:
  - regmap/component handles
  - jack/button detection work items and counters
  - jack detect source/polarity and OVCD tuning
  - IRQ id
  - sysclk/lrck/bclk/master mode arrays per AIF
  - PLL configuration cache
  - DMIC enable and headphone mute flags

Dependencies/integration role:
- Includes `<dt-bindings/sound/rt5651.h>`, so some externally defined DT-facing constants are expected.
- Uses kernel/ASoC-visible types inside `struct rt5651_priv` (`snd_soc_component`, `regmap`, `snd_soc_jack`, `gpio_desc`, `work_struct`, `delayed_work`).
- Serves as the ABI between the codec implementation and the hardware register layout.

Risks:
- This header is dense and correctness-critical; a wrong shift/mask silently writes the wrong hardware field.
- There are visible naming inconsistencies/typo candidates that deserve caution during modification, e.g. mixed macro naming styles and at least one suspicious constant alias pattern around DAC2 source selection.
- `struct rt5651_priv` mixes transport, clocking, and jack-detect state; future changes need to preserve its lifecycle assumptions from probe through PM and IRQ work.

Study notes:
- Pair this file with `rt5651.c`: almost every control, route, and event handler in the C file writes fields defined here.
- The most useful subsets to internalize first are:
  - power bits (`RT5651_PWR_*`)
  - I2S/clock/PLL fields
  - depop/headphone charge-pump fields
  - jack/IRQ/OVCD/GPIO fields
- The DT bindings include suggests jack-detect-source values are expected to come from firmware rather than being hardcoded in the C file.
