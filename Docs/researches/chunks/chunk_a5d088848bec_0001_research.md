# Chunk Research: chunk_a5d088848bec_0001

Source path: `sources/linux/sound/soc/codecs/wm5100.h`
Line range: 1-4681

## Scope

This chunk covers the opening 4,681 lines of the WM5100 ALSA SoC codec public/private header. It defines the include guard, imports ASoC and regmap types, declares the jack-detect helper entry point, then exposes most of the codec register address map and a large generated-style set of bitfield macros for the same register blocks.

The chunk is data-heavy rather than algorithmic. Its main purpose is to make the WM5100 hardware register layout available to the companion driver and table sources at compile time.

## APIs and Exported Interface

- Header guard: `WM5100_ASOC_H` protects all declarations and macros in the file.
- Included dependencies:
  - `<sound/soc.h>` for `struct snd_soc_component` and `struct snd_soc_jack`.
  - `<linux/regmap.h>` for regmap-facing codec register metadata users.
- Function prototype:
  - `int wm5100_detect(struct snd_soc_component *component, struct snd_soc_jack *jack);`
  - The prototype exposes a WM5100 jack/accessory detection helper to C files that include this header. The implementation is outside this chunk and possibly outside the visible sibling files.
- Clock/FLL selector constants:
  - `WM5100_CLK_AIF1`, `WM5100_CLK_AIF2`, `WM5100_CLK_AIF3`, `WM5100_CLK_SYSCLK`, `WM5100_CLK_ASYNCCLK`, `WM5100_CLK_32KHZ`, `WM5100_CLK_OPCLK`.
  - `WM5100_CLKSRC_*` values for MCLKs, SYSCLK, FLLs, AIF BCLKs, and async clock selection.
  - `WM5100_FLL1`, `WM5100_FLL2`, plus `WM5100_FLL_SRC_*` values for FLL reference selection.
- Register address map:
  - Starts at reset/revision/control registers such as `WM5100_SOFTWARE_RESET`, `WM5100_DEVICE_REVISION`, and `WM5100_CTRL_IF_1`.
  - Defines functional register addresses for clocking, ASRC/ISRC, FLL1/FLL2, charge pumps, LDO and mic bias, accessory/headphone/mic detect, input and output controls, audio interfaces, mixers, GPIO/pad controls, interrupts, EQ, DRC, high-pass filters, DSP controls, and DSP memory windows.
  - Publishes `WM5100_REGISTER_COUNT` as `1435` and `WM5100_MAX_REGISTER` as `0x97FF`; these are regmap/table sizing boundaries.
- Bitfield macro pattern:
  - Each field generally provides a raw bit value for single-bit fields, plus `_MASK`, `_SHIFT`, and `_WIDTH` macros.
  - Multi-bit fields expose at least `_MASK`, `_SHIFT`, and `_WIDTH`.
  - Examples include `WM5100_SYSCLK_SRC_MASK`, `WM5100_FLL1_N_MASK`, `WM5100_IN1L_VOL_MASK`, `WM5100_AIF1TX_SLOT_LEN_MASK`, `WM5100_GP1_FN_MASK`, `WM5100_IM_AIF1_ERR_EINT_MASK`, `WM5100_EQ1_B1_A_MASK`, and `WM5100_DRC_ATK_MASK`.

## Register/Field Coverage in This Chunk

- Prologue and top-level control:
  - Software reset, device revision, control-interface auto increment, tone generator, and PWM drive configuration.
- Clocking and sample-rate control:
  - SYSCLK, ASYNCCLK, 32 kHz clock source, sample-rate registers, and FLL1/FLL2 configuration fields including enable, output divider, fractional ratio, theta/lambda/N, reference clock source, and divider.
- Converter and sample-rate conversion blocks:
  - ASRC enable/status/rate fields.
  - ISRC1/ISRC2 decimator/interpolator enable fields and clock/rate selection fields.
- Power/accessory/input blocks:
  - Mic and headphone charge pumps, LDO1 bypass, mic-bias enable/level/rate/discharge/bypass fields.
  - Accessory, headphone, and mic detection control/status/level fields.
  - Input enable/status fields for IN1-IN4 left/right channels.
  - Input PGA, digital mute/volume, volume-update, volume ramp, DMIC support, OSR, and input mode fields.
- Output/audio path blocks:
  - Output enable/status fields for multiple OUT and headphone channels.
  - Output PGA/ANC source/mono/OSR fields, DAC volume limits, DAC digital volume/mute/update fields, AEC loopback fields, output ramp fields, and PDM speaker mute/format fields.
- Serial audio interfaces:
  - AIF1 has full eight-lane TX/RX slot and enable coverage; AIF2/AIF3 have two-lane slot and enable coverage.
  - Common AIF fields include BCLK polarity/force/master/frequency, LRCLK polarity/force/master/source, tri-state, rate, format, BCPF, word length, and slot length.
- Mixer and routing address map:
  - The register-address table defines many mixer source/volume register addresses for PWM, outputs, AIF TX, EQ, DRC, high-pass/low-pass, DSP, ASRC, and ISRC paths.
  - The visible field section only exposes generic `WM5100_MIXER_VOL_*` at this point; per-mixer source fields may be defined outside this chunk or omitted.
- GPIO, pads, and interrupts:
  - GPIO1-GPIO6 fields cover direction, pull-up/down, polarity, output configuration, debounce, level, and function.
  - Pad controls expose pull-up/down bits for clocks, reset/address, DMIC data, and AIF pins.
  - Interrupt status/raw/mask/debounce fields cover GPIO, DSP IRQs, speaker shutdown, headphone/accessory detection, DRC signal detection, ASRC/FLL locks, clock-generator errors, AIF/control-interface errors, and underclock conditions.
- DSP/EQ/DRC/filter blocks:
  - Register-address constants define DSP1-DSP3 control banks and their DM/PM/ZM memory windows.
  - Field macros in this chunk cover EQ1-EQ4 gains and coefficient registers, DRC1 control fields, and HPLPF1-HPLPF4 mode/enable/coefficient fields.
  - The chunk ends inside DSP control field definitions: DSP2 Control 30 fields are fully visible, and DSP1 Control 30 begins before the line-range boundary.

## Control Flow

There is no executable control flow in this header chunk. The only callable symbol is the `wm5100_detect()` declaration; callers and implementation are not present here.

Compile-time control is limited to:

- Include-guard gating through `#ifndef WM5100_ASOC_H` / `#define WM5100_ASOC_H`.
- Macro substitution of constants into downstream C code.

Runtime behavior is therefore indirect. Downstream code uses these constants to choose registers, set bit masks, shift field values, configure regmap readability/volatility, program clocks and audio routes, and interpret interrupt/status bits.

## State Model

This chunk models WM5100 hardware state as named 16-bit register fields over a sparse register address space:

- Register addresses identify persistent device state, volatile status state, or DSP memory regions.
- `_MASK`, `_SHIFT`, and `_WIDTH` macros define the bit layout used by register update helpers and value extraction code.
- Enable/status pairs appear throughout the file, for example input enables versus input enable status, ASRC enable versus ASRC status, output enables versus output status, interrupt latched status versus raw status versus masks.
- Volume/mute/update fields appear for ADC and DAC channels, making update bits such as `WM5100_IN_VU` and `WM5100_OUT_VU` shared state-control knobs across multiple per-channel registers.
- DSP memory windows are modeled by first/last address constants such as `WM5100_DSP1_PM_0` through `WM5100_DSP1_PM_1535`; sibling table code uses these ranges to treat whole windows as volatile/readable.

No C storage, structs, enums, static data, locks, or mutable software state are declared in this chunk.

## Dependencies and Integration

- `wm5100-tables.c` includes this header directly and consumes the register address macros in `wm5100_volatile_register()` and `wm5100_readable_register()`. In particular, it uses `WM5100_*` register constants in switch cases and the DSP memory range endpoints for range checks.
- The included ASoC header provides the component and jack types needed by `wm5100_detect()`.
- The included regmap header signals that these register constants are intended for Linux regmap callbacks/configuration, even though this chunk itself does not declare a `struct regmap_config`.
- Other WM5100 implementation files, if present in another subset or missing from this snapshot, are expected to consume the clock/FLL selector macros, bitfield masks, and field shifts for DAI, power, DAPM, IRQ, and jack-detection setup.
- The macro names are hardware-contract names. Changing any numeric value changes the driver-to-device ABI and can silently misprogram hardware.

## Risks and Maintenance Notes

- The header appears generated or generated-adjacent: it contains thousands of repetitive register and field definitions. Manual edits are error-prone and should be validated against the WM5100 register specification and any generator source if available.
- Several shared field macros are intentionally repeated with identical definitions in multiple register sections, such as `WM5100_IN_VU` and `WM5100_OUT_VU`. If a compiler configuration treats macro redefinition warnings strictly, these repeated identical definitions could become noisy unless accepted by the build policy.
- Register naming irregularities exist and may be ABI-preserving historical artifacts, for example `WM5100_ISRC_2_CTRL1` beside `WM5100_ISRC_2_CTRL_2`, and output register names where `OUT_VOLUME_4L` is followed by DAC volume limit names for later outputs. Renaming them would break downstream code even if it improves consistency.
- Sparse register ranges and skipped control numbers are meaningful. Code that assumes contiguous register addresses from name sequences could access reserved or invalid hardware locations.
- `WM5100_REGISTER_COUNT` and `WM5100_MAX_REGISTER` must stay synchronized with the readable/default table logic. A mismatch can break regmap cache sizing, register validation, or debug dumps.
- DSP memory ranges are large and volatile. Incorrect endpoint macros could cause regmap to cache volatile memory or reject valid DSP accesses.
- The chunk boundary cuts through DSP control definitions, so conclusions about all DSP bitfields are incomplete.

## Unresolved Cross-Chunk References

- `wm5100_detect()` is only declared here. Its implementation, call sites, jack-reporting behavior, and interaction with accessory/mic/headphone detect fields must be resolved from other files or chunks.
- The header continues after line 4681. DSP1 Control 30 is incomplete at this boundary, and DSP1/DSP3 control fields plus the closing include guard are expected in the following chunk.
- Address constants for many mixer/routing registers are visible, but corresponding per-source bitfield definitions are not fully visible in this range. Later chunks or companion generated tables may define or rely on these fields.
- The register defaults, readable/writeable/volatile classification, and regmap configuration are outside this chunk. `wm5100-tables.c` visibly consumes the constants, but the full integration contract requires its remaining contents.
- Any machine-driver or board-level users of the `WM5100_CLK_*`, `WM5100_CLKSRC_*`, and `WM5100_FLL_SRC_*` selectors are not visible in this chunk.
