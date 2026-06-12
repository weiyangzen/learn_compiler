# Chunk Research: chunk_2399a43ea239_0002

Source path: `sources/linux/include/linux/mfd/arizona/registers.h`
Line range: 4707-8160

## Scope

This chunk is a generated-style portion of the Arizona MFD register header. It contains C preprocessor constants for bit values, masks, shifts, and widths for Wolfson/Cirrus Arizona codec register fields. The range begins in the tail of the SLIMbus TX enable definitions from the previous register block, then covers SLIMbus port status, IRQ control, GPIO/pad control, interrupt status/mask/raw-status blocks, always-on detection IRQs, audio processing controls, sample-rate converters, clock control, ADC reformatter fields, and the first DSP1 control/status fields. It ends at the file-level `#endif`.

There are no functions, structs, enums, inline helpers, or executable statements in this range. The public surface is 2,683 visible `#define` lines grouped under 186 register-comment headings.

## APIs And Data Defined

- SLIMbus field macros include the chunk-boundary tail of `ARIZONA_SLIMTX4_ENA_WIDTH` through `ARIZONA_SLIMTX1_ENA_WIDTH`, then complete RX/TX port status fields for ports 1-8 in `R1527` and `R1528`.
- IRQ and pad setup fields include `ARIZONA_IRQ_POL`, `ARIZONA_IRQ_OP_CFG`, `ARIZONA_GP_DBTIME_*`, `ARIZONA_SW1_MODE_*`, pull-up/pull-down controls for LDO1 enable, MCLK pins, reset/address/MICD pins, DMIC data pins, and AIF1/AIF2/AIF3 RX/BCLK/LRCLK pins.
- Primary IRQ1 status and mask blocks define `*_EINT1` and `IM_*_EINT1` fields for GPIOs, DSP RAM ready/IRQ events, clock/FLL/ASRC/DRC/HP/MIC/speaker/error conditions, boot/DCS completion, and headphone/speaker short-circuit events.
- IRQ2 mirrors many IRQ1 concepts as `*_EINT2` and `IM_*_EINT2`, but the visible DSP status-2 group is smaller than IRQ1: it includes `DSP1_RAM_RDY`, `DSP_IRQ1`, and `DSP_IRQ2` rather than the full DSP1-4/DSP_IRQ1-8 set.
- Several `ARIZONA_V2_*` and `ARIZONA_V2_IM_*` alternate-layout macros define shifted bit positions for later devices. They cover moved AIF, CTRLIF, mixer dropped sample, async/sysclk low, ISRC config, and ASRC config error fields.
- Raw status blocks define `*_STS` fields for unmasked hardware state, including DSP status, clock/lock/error status, overclocked and underclocked subsystem status, short-circuit/shutdown status, IRQ pin state, ADSP2 IRQ0, AOD raw status, and jack debounce state.
- Always-on detection blocks define wake and trigger controls (`JD1`, `JD2`, `GP5`, `MICD_CLAMP`), IRQ1/IRQ2 rise/fall event bits, matching masks, raw status, and debounce bits.
- Audio processing controls include `FX_RATE` and `FX_STS`; EQ1-EQ4 controls and coefficient registers; DRC1/DRC2 signal detection, noise gate, quick-release, attack/decay, gain, compression, and knee fields; and LHPF1-LHPF4 mode/enable/coefficients.
- Converter and clock controls include ASRC enable/rate fields, ISRC1-ISRC3 high/low sample-rate and clock-select fields, ISRC interpolation/decimation/notch enable bits, clock latch/noise-gate set/clear controls, ANC source select, FCL/FCR ADC reformatter microphone mode fields, and DSP1 rate/enable/start/clock/status fields.
- Every field follows the local macro convention: a field value macro for single-bit fields where present, plus `_MASK`, `_SHIFT`, and `_WIDTH` forms used by regmap, ALSA SoC controls, DAPM widgets, and device-specific drivers.

## Control Flow

This chunk has no runtime control flow. It affects runtime behavior through code that includes `registers.h` and uses these constants to read or update hardware registers.

Typical consuming flow:

1. A codec, MFD, IRQ, or audio-control source includes `include/linux/mfd/arizona/registers.h`.
2. The source uses a register-address macro defined elsewhere in this same header, such as `ARIZONA_EQ1_1`, `ARIZONA_ASRC_ENABLE`, or an IRQ register address.
3. It combines that register address with a chunk-local field macro, commonly passing `_MASK`/`_SHIFT` values into regmap update helpers, ALSA `SOC_SINGLE*` controls, DAPM widgets, or IRQ-mask setup tables.
4. At runtime, those consumers program codec state: interrupt routing and masking, pad biasing, audio EQ/DRC/HPF blocks, ASRC/ISRC paths, clock gating, ANC source selection, ADC reformatter mode, or DSP1 lifecycle/status handling.

The `ARIZONA_V2_*` alternate-layout fields create a device-version branch in consumers: code must select the base or V2 bit positions according to the concrete Arizona-family device.

## State And Data Effects

- The chunk itself is immutable compile-time data and performs no reads or writes.
- Hardware state affected by consumers includes SLIMbus port status observation, IRQ polarity/output configuration, global IRQ1/IRQ2 masking, raw event status reads, AOD/jack-detect wake configuration, pad pull-up/pull-down behavior, audio signal processing parameters, sample-rate converter enables/rates, clock set/clear latches, and DSP1 enable/start/status bits.
- The IRQ status/mask/raw-status definitions are related but not interchangeable. `*_EINT1`/`*_EINT2` are latched interrupt status fields, `IM_*` fields are mask bits, and `*_STS` fields are raw status observations.
- The EQ and DRC blocks define parameter storage rather than algorithms. For EQ1-EQ4, register groups are repeated: control registers expose band gains and enables, while following 16-bit fields hold coefficients (`A`, `B`, `C`, `PG`) for bands. For DRC1/DRC2, ctrl1-ctrl5 fields expose detection thresholds, gate/compression behavior, gains, and knee points.
- The ISRC and ASRC fields gate data-path availability: enabling an interpolator/decimator or changing an FSH/FSL/rate/clock-select field can alter active audio routing, sample-rate conversion, and clock requirements.
- DSP1 fields control multiple staged resources: memory enable, system enable, core enable, start bit, clock source, RAM readiness, ping/pong buffer fullness, and active WDMA channels.

## Dependencies

- Register address macros for the fields in this chunk are mostly outside the requested lines, earlier in `sources/linux/include/linux/mfd/arizona/registers.h`. Examples include `ARIZONA_EQ1_1`, `ARIZONA_ASRC_ENABLE`, and DSP/IRQ register addresses used with these field masks.
- `sources/linux/drivers/mfd/arizona-irq.c` consumes IRQ polarity and the interrupt status/mask register definitions to configure and service Arizona-family interrupts.
- Codec drivers under `sources/linux/sound/soc/codecs/`, including `wm5102.c`, `wm5110.c`, `wm8997.c`, `wm8998.c`, and `cs47l24.c`, consume EQ, ASRC, DRC, HPF, clock, and related field shifts/masks in ALSA controls and DAPM widgets.
- Consumers depend on Linux regmap and ASoC helper APIs to apply these field constants safely. This header supplies bit layout only; it does not provide locking, volatile/register-cache policy, sequencing, or device-revision selection.
- Device-specific Arizona-family data determines which register blocks and alternate layouts are valid for a given chip. The chunk exposes common names across variants but does not encode per-device availability.

## Risks And Invariants

- The main invariant is exact hardware-map fidelity. A single wrong mask or shift can silently program the wrong bit in a codec register.
- `_MASK`, `_SHIFT`, and `_WIDTH` triples must stay internally consistent. For example, a 4-bit field shifted by 11 should have a mask covering bits 14:11; mismatches would break generic field-update helpers and ALSA controls.
- Single-bit field value macros and their `_MASK` forms are intentionally equal. Multi-bit fields often expose only `_MASK`, `_SHIFT`, and `_WIDTH`; code should not assume every field has a bare value macro.
- IRQ1, IRQ2, mask, and raw-status blocks look repetitive but are not always identical. Copying field sets across blocks can introduce false definitions, especially around DSP IRQ coverage and alternate-layout V2 fields.
- The alternate-layout comments say only moved fields are specified. Consumers must combine V2 macros with base-layout definitions carefully rather than treating V2 blocks as complete replacements.
- There are visible generated-comment issues that should not drive behavior: `ARIZONA_SPK_OVERHEAT_WARN_EINT1_MASK` has a comment spelling `SPK_OVERHEAD_WARN_EINT1`, `R3332 (0xD05)` labels an alternate layout while the preceding status-5 register is `0xD04`, and the `R3340 (0xD0C)` alternate-layout comment is repeated inside the IRQ2 mask section. Numeric macro values and names are the authoritative API in this header.
- Several comments describe bit ranges in ascending notation like `[4:6]` or `[2:3]` while masks and shifts imply the conventional high-to-low ranges. Tooling should validate against numeric masks, not only comment text.
- Because this range ends with the file `#endif`, it is the final chunk of the header, but it starts mid-register-family. The initial SLIMbus TX enable register heading and higher-numbered TX enable fields are unresolved in the previous chunk.

## Unresolved Cross-Chunk References

- The source range begins at `ARIZONA_SLIMTX4_ENA_WIDTH`, so the containing SLIMbus TX enable register heading and the definitions for `SLIMTX8` through part of `SLIMTX4` are outside this chunk.
- Register address macros paired with most field definitions are earlier in `registers.h`; this chunk alone cannot resolve numeric register addresses for field names such as `ARIZONA_EQ1_B1_GAIN_MASK` or `ARIZONA_DSP1_START`.
- Per-device selection of base vs `ARIZONA_V2_*` alternate layouts is implemented in driver code outside this chunk.
- Field value enumerations, legal value ranges beyond raw bit widths, reset defaults, volatile/cache policy, and required sequencing are not present here; they must be inferred from datasheets or consumer drivers.
- Earlier chunks likely define the include guard opening, the register-address namespace, and preceding audio/interrupt field groups. This chunk only confirms the closing `#endif`.
