## `sources/bpf-next/include/linux/mfd/arizona/registers.h`

**Purpose:** This chunk is a hardware register field definition header for Arizona-family MFD/audio codec devices. It exposes preprocessor constants for register bit values, masks, shifts, and widths so C drivers can read, update, and test individual hardware fields safely.

**Important symbols/configuration:** The visible range covers SLIMbus RX/TX enables and status, IRQ polarity/output config, GPIO debounce, pad pull-up/pull-down controls, large IRQ1/IRQ2 status and mask maps, raw interrupt status, AOD wake/jack-detect IRQ fields, FX/EQ/DRC/HPLPF/ASRC/ISRC controls, clock control, ANC/FCL/FCR ADC reformatter selectors, and DSP1 control/status fields. Most symbols follow the pattern `ARIZONA_<FIELD>`, plus `_MASK`, `_SHIFT`, and `_WIDTH`.

**Dependencies:** This header has no visible includes or executable code in the chunk. Its consumers are expected to be C driver code using these macros with register-map helpers or direct register access. The chunk ends with `#endif`, indicating it belongs to a guarded header whose opening guard is outside the provided view.

**Integration role:** These macros form the ABI-like contract between the Linux driver and fixed hardware register layouts. They let MFD, IRQ, codec, DSP, audio-routing, jack-detect, and clocking code avoid hard-coded bit numbers when programming Arizona devices.

**Risks:** Register-definition errors are high impact: a wrong mask or shift can silently program unrelated hardware bits. Alternate-layout symbols such as `ARIZONA_V2_*` are especially sensitive because later devices move interrupt fields; using non-V2 macros on V2 layouts would report or mask the wrong interrupt. There are visible copy/comment hazards: one comment says `SPK_OVERHEAD_WARN_EINT1` while the symbol is `SPK_OVERHEAT_WARN_EINT1`, and one alternate-layout comment labels `R3332 (0xD05)` despite the surrounding status numbering suggesting close attention is needed.

**Study notes:** Treat this file as generated or specification-derived data rather than logic. When reading users, map each register block by address comment first, then field suffix: `_EINT1/_EINT2` are latched interrupt lines, `IM_` fields are masks, `_STS` fields are raw/status observations, and `_ENA` fields enable processing blocks or channels. For EQ/DRC sections, the repeated numbered blocks show parallel hardware instances with nearly identical register layouts.
