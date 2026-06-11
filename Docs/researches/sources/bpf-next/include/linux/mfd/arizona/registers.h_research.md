# Research: sources/bpf-next/include/linux/mfd/arizona/registers.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/include/linux/mfd/arizona/registers.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/include/linux/mfd/arizona/registers.h/chunk-8287c8bbe0ae-00001-of-00002_research.md` |
| 2 | 262144-488205 | `Docs/researches/chunks/sources/bpf-next/include/linux/mfd/arizona/registers.h/chunk-8287c8bbe0ae-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-8287c8bbe0ae-00001-of-00002`

## `sources/bpf-next/include/linux/mfd/arizona/registers.h`

This header is a generated-style register map for Wolfson/Cirrus “Arizona” MFD audio codecs. It defines numeric register addresses and bitfield metadata used by driver code to read, write, mask, and shift 16-bit hardware registers. The file is guarded by `_ARIZONA_REGISTERS_H` and carries GPL-2.0-only licensing.

Important symbols are almost entirely `#define`s. The first large block maps register names to addresses, covering reset/revision, SPI/I2C control, write sequencer, tone/PWM/haptics, clocks/FLLs, regulators and mic bias, jack/headphone/mic detect, ADC/DAC input/output controls, mixers, DSP blocks, GPIO/interrupts, EQ/DRC/ASRC/ISRC, AIF1-3, SPDIF, and SLIMbus. The second block defines bitfields as `*_MASK`, `*_SHIFT`, and `*_WIDTH`, often with a raw bit value alias such as `ARIZONA_SYSCLK_ENA 0x0040`.

Dependencies are implicit rather than via includes: downstream C code is expected to include this header and use these constants with Linux register access helpers such as regmap-style update/read/write operations. The file itself includes no other headers and declares no functions, structs, or enums.

Integration role: this is ABI/hardware-contract source. The constants encode the device register layout, so codec, MFD, clock, regulator, GPIO, interrupt, jack-detect, DAPM/routing, DSP, and bus-interface drivers can share one authoritative map. Repeated channel families show regular address layouts: AIF1 at `0x500`, AIF2 at `0x540`, AIF3 at `0x580`; DSP1-4 control windows at `0x1100`, `0x1200`, `0x1300`, `0x1400`; many mixer inputs use source/volume pairs at adjacent addresses.

Risks and gotchas visible in this chunk:
- Several generic names are intentionally redefined in repeated register sections, e.g. `ARIZONA_IN_VU` and `ARIZONA_OUT_VU`; repeated identical `#define`s are tolerated only if values stay identical.
- Variant-specific macros coexist with common ones, notably `WM8998_HP_RATE_*` and `WM8998_DRE*`; callers must select the correct variant bit layout.
- Some comments appear inconsistent or suspicious, such as `ARIZONA_MICDET_ADCVAL_MASK` showing comment bits `[15:8]` while mask is `0x007F`, and `ARIZONA_SPD1_CLKACU_WIDTH` is `0` with shift `2`.
- The provided chunk ends mid-definition at `ARIZONA_SLIMTX4_ENA_SHIFT`, so later SLIMbus TX fields and the header closing guard are not visible here.
- Because values map directly to hardware, typo-level changes can silently misprogram devices; edits should be cross-checked against datasheets or generated source.

Study notes: read this file as a hardware namespace, not as executable logic. Address macros identify registers; field macros describe how to update bits safely: clear with `MASK`, insert `(value << SHIFT)`, and respect `WIDTH`. The visible structure is organized by register address order, which makes it useful for correlating driver writes with datasheet register pages.

### Chunk 2: `chunk-8287c8bbe0ae-00002-of-00002`

## `sources/bpf-next/include/linux/mfd/arizona/registers.h`

**Purpose:** This chunk is a hardware register field definition header for Arizona-family MFD/audio codec devices. It exposes preprocessor constants for register bit values, masks, shifts, and widths so C drivers can read, update, and test individual hardware fields safely.

**Important symbols/configuration:** The visible range covers SLIMbus RX/TX enables and status, IRQ polarity/output config, GPIO debounce, pad pull-up/pull-down controls, large IRQ1/IRQ2 status and mask maps, raw interrupt status, AOD wake/jack-detect IRQ fields, FX/EQ/DRC/HPLPF/ASRC/ISRC controls, clock control, ANC/FCL/FCR ADC reformatter selectors, and DSP1 control/status fields. Most symbols follow the pattern `ARIZONA_<FIELD>`, plus `_MASK`, `_SHIFT`, and `_WIDTH`.

**Dependencies:** This header has no visible includes or executable code in the chunk. Its consumers are expected to be C driver code using these macros with register-map helpers or direct register access. The chunk ends with `#endif`, indicating it belongs to a guarded header whose opening guard is outside the provided view.

**Integration role:** These macros form the ABI-like contract between the Linux driver and fixed hardware register layouts. They let MFD, IRQ, codec, DSP, audio-routing, jack-detect, and clocking code avoid hard-coded bit numbers when programming Arizona devices.

**Risks:** Register-definition errors are high impact: a wrong mask or shift can silently program unrelated hardware bits. Alternate-layout symbols such as `ARIZONA_V2_*` are especially sensitive because later devices move interrupt fields; using non-V2 macros on V2 layouts would report or mask the wrong interrupt. There are visible copy/comment hazards: one comment says `SPK_OVERHEAD_WARN_EINT1` while the symbol is `SPK_OVERHEAT_WARN_EINT1`, and one alternate-layout comment labels `R3332 (0xD05)` despite the surrounding status numbering suggesting close attention is needed.

**Study notes:** Treat this file as generated or specification-derived data rather than logic. When reading users, map each register block by address comment first, then field suffix: `_EINT1/_EINT2` are latched interrupt lines, `IM_` fields are masks, `_STS` fields are raw/status observations, and `_ENA` fields enable processing blocks or channels. For EQ/DRC sections, the repeated numbered blocks show parallel hardware instances with nearly identical register layouts.
