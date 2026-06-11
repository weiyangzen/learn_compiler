# Research: sources/bpf-next/include/linux/mfd/wm8994/registers.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/include/linux/mfd/wm8994/registers.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/include/linux/mfd/wm8994/registers.h/chunk-71d5e2c8b175-00001-of-00002_research.md` |
| 2 | 262144-291493 | `Docs/researches/chunks/sources/bpf-next/include/linux/mfd/wm8994/registers.h/chunk-71d5e2c8b175-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-71d5e2c8b175-00001-of-00002`

## `sources/bpf-next/include/linux/mfd/wm8994/registers.h`

This chunk is the start of a Linux kernel MFD register definition header for Wolfson/Cirrus WM8994-family audio codecs, with variant symbols for WM8958 and WM1811. It contains only preprocessor constants: register addresses and bitfield metadata used by codec, MFD, ASoC, GPIO, interrupt, clocking, power, mixer, DSP, and audio-interface drivers to issue precise register reads/writes.

Important symbols and configuration include the register address map from `WM8994_SOFTWARE_RESET` at `0x00` through visible high ranges such as DSP/firmware registers, MBC registers, and the write sequencer window `WM8994_WRITE_SEQUENCER_0` through `WM8994_WRITE_SEQUENCER_511` at `0x3000`-`0x31ff`. Global bounds are defined as `WM8994_REGISTER_COUNT 736`, `WM8994_MAX_REGISTER 0x31FF`, and `WM8994_MAX_CACHED_REGISTER 0x749`, implying a sparse register map and a cacheable low/register-control subset rather than caching every high DSP/write-sequencer address.

Field definitions follow a regular generated pattern: each field usually has a value or mask macro plus `_MASK`, `_SHIFT`, and `_WIDTH`. Visible groups cover power management (`*_ENA`, VMID, bias), analogue input/output mixers, speaker/class-D controls, anti-pop and MICBIAS, charge pump, DC servo, chip revision/control interface, write sequencer control, AIF1/AIF2/AIF3 clocking and serial audio formats, FLL1/FLL2, DAC/ADC volumes, filters, DRC, EQ coefficient registers, DAC mixer routing, oversampling, sidetone, pull controls, and jack detection.

Dependencies are intentionally minimal: this header has only an include guard and no included headers. Its integration role is as a shared hardware contract for other kernel source files. Consumers are expected to combine masks and shifts with Linux register-access helpers, likely regmap/MFD/ASoC code elsewhere, but no such use sites are visible in this chunk.

Risks and quirks: several names are intentionally reused for paired left/right registers, such as `WM8994_IN1_VU`, `WM8994_HPOUT1_VU`, `WM8994_MIXOUT_VU`, and volume-update bits. The visible chunk also repeats the `WM8958_MICD_LVL`, `WM8958_MICD_VALID`, and `WM8958_MICD_STS` definitions for Mic Detect 3. Register aliases exist, for example `WM1811_JACKDET_CTRL` shares address `0x705` with `WM8994_GPIO_6`. These patterns are normal for generated hardware headers but make broad textual refactors risky. The chunk ends mid-definition at `WM8994_SPKMODE_PU_MASK`, so later pull-control fields and the file terminator are not visible here.

Study notes: treat these macros as authoritative hardware constants, not logic. Check variant prefixes before use: `WM8994_`, `WM8958_`, and `WM1811_` indicate chip-family differences. Do not assume `REGISTER_COUNT` corresponds to `MAX_REGISTER + 1`; the map is sparse. For binary or ABI-sensitive tooling, the important facts are the 16-bit-style register fields, sparse 0x0000-0x31ff address space, and exact mask/shift values used to encode hardware state.

### Chunk 2: `chunk-71d5e2c8b175-00002-of-00002`

## `sources/bpf-next/include/linux/mfd/wm8994/registers.h`

This chunk is a hardware register-definition header for Wolfson/Cirrus WM8994-family devices, with later sections covering WM8958 DSP2-specific registers. It does not implement logic; it defines the register/bitfield ABI that codec/MFD/ASoC drivers use to read, mask, and write device state reliably.

Important symbols and configuration:
- `WM8994_*_EINT`, `*_MASK`, `*_SHIFT`, `*_WIDTH` define interrupt-status bitfields for `R1840` and `R1841`, including GPIO external interrupts (`GP1`..`GP11`), thermal events, mic detect/short, FLL/SRC lock, FIFO errors, and DRC signal detect.
- `WM8994_*_STS` mirrors many of the same events in `R1842` as raw status bits, separating latched/interrupt-visible state from underlying hardware state.
- `WM8994_IM_*` defines per-source interrupt mask bits in `R1848` and `R1849`, plus global IRQ masking via `WM8994_IM_IRQ` in `R1856`.
- `WM8994_*_DB` in `R1864` controls debounce for selected IRQ sources, especially thermal and microphone-related events.
- `WM8958_DSP2_*` covers DSP2 enable/config (`R2304`/`R2305`), firmware/build metadata (`R2560`..`R2565`), and execution control (`R2573`) with run/stop bits.

Dependencies and integration role:
- The header’s consumers are driver code that performs register I/O, typically through Linux register-access helpers such as regmap-style masked updates. The visible file itself is dependency-light: it contributes constants only.
- These constants are effectively part of the hardware ABI. Any driver handling WM8994/WM8958 interrupts, debounce setup, microphone jack detection, clock-lock monitoring, or DSP2 lifecycle control depends on these exact values.
- The repeated `MASK`/`SHIFT`/`WIDTH` pattern supports generic bitfield extraction/composition helpers and reduces magic numbers in driver code.

Risks:
- The interface is entirely macro-based, so there is no type safety; mixing `*_EINT`, `*_STS`, and `IM_*` fields is easy and would silently target the wrong register semantics.
- Very similar naming across interrupt status, raw status, and mask registers increases the chance of driver bugs when acknowledging or enabling interrupts.
- DSP2 control bits such as `RUN`, `RUNR`, `STOP`, `STOPI`, `STOPS`, and `STOPC` look stateful and easy to misuse without the datasheet or calling code that defines required sequencing.
- This chunk starts mid-file, so any shared register-number macros, comments, or family-variant guards outside the visible region are unavailable here.

Study notes:
- Read this as three clusters: interrupt-reporting (`R1840`..`R1842`), interrupt-masking/debounce (`R1848`..`R1864`), and WM8958 DSP2 control/metadata (`R2304` onward).
- For each symbol family, the suffix encodes semantics: `EINT` = interrupt status, `STS` = raw status, `IM_` = mask, `DB` = debounce.
- The WM8958-prefixed portion indicates this header spans related codec variants, so consumers likely branch by chip ID while reusing one register namespace.
