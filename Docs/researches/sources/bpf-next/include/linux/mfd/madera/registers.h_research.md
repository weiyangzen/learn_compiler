# Research: sources/bpf-next/include/linux/mfd/madera/registers.h

Source group: `group-003776-cc84102df85f`
Grouped report: `Docs/researches/groups/group-003776-cc84102df85f_research.md`

## `sources/bpf-next/include/linux/mfd/madera/registers.h`
- Purpose: register map and bitfield catalog for Madera-family codecs, covering common and chip-specific register addresses plus per-field masks/shifts.
- Important symbols: thousands of `MADERA_*`, `CS47L*_*`, and related macros spanning clocks/FLLs, micbias, headphone detect, inputs/outputs, AIFs, Slimbus, DSP/ASRC/ISRC/DFC blocks, GPIOs, IRQs, OTP, and bitfield masks/shifts.
- Dependencies: none beyond preprocessor; this is a pure ABI/hardware-definition header.
- Integration role: canonical source for register programming across all Madera subdrivers; chip-specific aliases show how a shared driver can target multiple silicon variants with slightly different maps.
- Risks/study notes: several addresses are intentionally aliased across chips (`CS47L92_*` vs `MADERA_*`), so callers must pick macros appropriate to `madera->type`; the file mixes 16-bit register-space addresses with large DSP/OTP addresses, so regmap configuration width/range handling is critical; study by subsystem block rather than linearly because the file is auto-generated style data, not logic.
