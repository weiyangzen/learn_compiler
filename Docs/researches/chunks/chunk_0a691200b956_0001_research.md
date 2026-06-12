# Chunk Research: chunk_0a691200b956_0001

Source path: `sources/linux/include/linux/mfd/wm8994/registers.h`
Line range: 1-4379

## Scope

This chunk contains the start of the WM8994 MFD register-definition header: license/header comments, include guard, the complete register-address macro list, register-count/cache boundary macros, and most of the field-definition macro section through the end of `R1825 (0x721) - Pull Control (2)`. The chunk ends immediately before `R1840 (0x730) - Interrupt Status 1`, so interrupt field definitions and the header footer are outside this range.

The file is declarative C preprocessor API, not executable logic. It exposes numeric register addresses and bitfield metadata for WM8994-family audio codecs and related variants such as WM8958 and WM1811.

## APIs And Macro Surface

- Header guard API:
  - `__MFD_WM8994_REGISTERS_H__` protects the declarations in this header. The matching `#endif` is not visible in this chunk because it occurs after line 4379.
- Register-address macros:
  - `WM8994_*`, `WM8958_*`, and `WM1811_*` macros map symbolic register names to numeric register addresses. The visible address map spans low analogue/audio power registers (`0x00` through `0x60`), mic detect (`0xD0`-`0xD2`), chip/control/write-sequencer control (`0x100`-`0x111`), clock/FLL/audio-interface blocks (`0x200`-`0x323`), digital volume/filter/DRC/EQ/routing blocks (`0x400`-`0x621`), GPIO/pull/interrupt-related register addresses (`0x700`-`0x748`), WM8958 DSP and firmware metadata/register blocks (`0x900`-`0x260B`), and the full write sequencer address run `WM8994_WRITE_SEQUENCER_0` through `_511` at `0x3000`-`0x31FF`.
  - `WM8994_REGISTER_COUNT` is `736`, `WM8994_MAX_REGISTER` is `0x31FF`, and `WM8994_MAX_CACHED_REGISTER` is `0x749`.
- Field-definition macros:
  - Each visible field generally provides a value macro for single-bit fields plus `_MASK`, `_SHIFT`, and `_WIDTH` companions. Multi-bit fields usually provide `_MASK`, `_SHIFT`, and `_WIDTH` without a direct value macro.
  - The field section covers software reset; power management; analogue input, output, speaker, line, anti-pop, MICBIAS, LDO, charge-pump, class-W, DC-servo, analogue headphone, mic-detect, chip revision, control interface, write-sequencer control, AIF clocking/rates, FLL1/FLL2, AIF1/AIF2/AIF3 serial interface control, digital volumes, ADC/DAC filters, noise gates, DRC, EQ coefficients, digital mixer routing, DAC output volume/softmute, oversampling, sidetone, WM1811 jack-detect control, and pull-control fields.

## Control Flow

There is no runtime control flow in this chunk. The only preprocessing control flow is the include guard:

1. `#ifndef __MFD_WM8994_REGISTERS_H__`
2. `#define __MFD_WM8994_REGISTERS_H__`
3. The macro body visible in this chunk.

Consumers provide all runtime behavior by including the header and using these constants with register-map, MFD, regulator, IRQ, GPIO, ASoC codec, or platform-driver logic elsewhere.

## State And Data Ownership

- The chunk declares no variables, structures, functions, allocations, locks, or ownership-bearing objects.
- Hardware state is represented indirectly by constant addresses and field masks. Any actual state lives in device registers and in external driver data structures that use these macros.
- The macro names encode a shared ABI contract between Linux drivers and the WM8994-family register map. For example, `*_MASK`, `*_SHIFT`, and `*_WIDTH` constants are intended to be combined with bitfield helpers or manual masking/shifting in caller code.

## Dependencies

- This header has no `#include` directives in the visible range. It depends only on the C preprocessor and integer literal syntax.
- Downstream dependencies are external to this chunk:
  - Linux MFD and ASoC WM8994 drivers include these names to read, write, cache, and update codec registers.
  - Regmap-style code depends on `WM8994_MAX_REGISTER`, `WM8994_MAX_CACHED_REGISTER`, and register address constants to size and validate register cache/IO operations.
  - Bitfield users depend on the `_MASK`, `_SHIFT`, and `_WIDTH` naming convention staying consistent.
  - Variant-specific users must distinguish `WM8994_`, `WM8958_`, and `WM1811_` symbols because not all registers or fields apply to every chip.

## Register Families Visible In This Chunk

- Analogue and power blocks:
  - Software reset, power management 1-6, input mixers, line input volumes, output volumes, speaker mixer/Class-D controls, speaker volume, output mixers, HPOUT2, line mixers, additional control, anti-pop, MICBIAS, LDO, charge pump, class-W, DC servo, analogue headphone, and mic-detect fields.
- Clocking and digital interfaces:
  - AIF1/AIF2 clocking, global clocking, AIF rates, rate status, FLL1/FLL2 controls, WM8958 EFS fields, AIF1/AIF2/AIF3 format/word-length/clock polarity/master-slave/data-inversion fields, and AIF LRCLK/BCLK dividers.
- Digital processing and routing:
  - AIF1/AIF2 ADC/DAC volumes, ADC high-pass filter controls, DAC mute/de-emphasis/3D controls, WM8958 noise gates, DRC controls, EQ gains and 16-bit EQ coefficient registers, DAC mixer volumes/routing, AIF1 ADC mixer routing, DAC output volumes, softmute, oversampling, and sidetone.
- GPIO, pull, interrupt address map:
  - The address list includes GPIO registers 1-11, pull controls 1-2, interrupt status/mask/control, and IRQ debounce. The field-definition part of this chunk reaches only jack-detect and pull-control fields; interrupt status field definitions begin after this chunk.
- WM8958 DSP/firmware/register blocks:
  - Address macros cover DSP2 program/config/version/test/configuration registers, firmware build/id/version registers, MBC cutoff/filter/coefficient registers, and RMS limit registers. Their field definitions are mostly outside the visible line range.
- Write sequencer:
  - The address list includes `WM8994_WRITE_SEQUENCER_0` through `WM8994_WRITE_SEQUENCER_511`, a dense sequence from `0x3000` through `0x31FF`.

## Risks And Edge Cases

- This header is a hardware ABI surface. A wrong literal, mask, shift, or width can silently misprogram real codec hardware. The risk is high even though the code has no executable branches.
- Some symbol names are intentionally shared across multiple registers. Examples include volume update bits such as `WM8994_AIF1ADC1_VU` on left/right volume registers and repeated `WM8958_AIF1_LRCLK_INV` definitions for AIF1 ADC and DAC LRCLK registers. These duplicate macro definitions are legal only because the replacement values match; changing one occurrence without the others would produce compiler redefinition warnings or inconsistent ABI documentation.
- Variant-specific macros are intermixed. Callers must not assume a `WM8958_` or `WM1811_` field is valid on plain WM8994 hardware solely because it appears in this common header.
- Register address coverage is sparse in places. `WM8994_MAX_REGISTER` covers the high write-sequencer range, while `WM8994_MAX_CACHED_REGISTER` stops at `0x749`; callers must use the cache boundary rather than assuming all addresses up to the maximum register are cacheable.
- The chunk boundary splits the field-definition section. The visible range finishes `R1825 (0x721) - Pull Control (2)` but does not include subsequent interrupt field definitions, DSP fields, or the final include-guard close.
- Macro-only headers are hard to validate with local unit tests. Correctness depends on cross-checking against the codec datasheet and existing driver behavior.

## Unresolved Cross-Chunk References

- Lines after 4379 define the field macros for interrupt status/raw/mask/control, IRQ debounce, DSP2 program/config/version fields, and the closing `#endif`.
- Drivers that consume this header are outside this chunk; they determine how these constants are applied to regmap reads/writes, cache policy, interrupt handling, power sequencing, DAPM routing, and codec controls.
- The source of truth for the register map is not visible here. Any whole-file assessment should compare this generated-style header with the relevant WM8994/WM8958/WM1811 datasheet tables and with sibling WM8994 driver files.
