# Research: sources/binutils-gdb/libdecnumber/decCommon.c

Source group: `group-000518-fe35c591fc6c`
Grouped report: `Docs/researches/groups/group-000518-fe35c591fc6c_research.md`

## `sources/binutils-gdb/libdecnumber/decCommon.c`
- Purpose: shared support layer for all fixed-size decimal formats (`decSingle`, `decDouble`, `decQuad`): encoding/decoding fields, final rounding/storage, string conversion, wider/narrower conversion, and coefficient/exponent getters/setters.
- Important symbols/configuration:
  - Format selection is compile-time via `DECPMAX`, defining `SINGLE/DOUBLE/QUAD` and default context kind.
  - Core tables: `DECCOMBEXP`, `DECCOMBWEXP`, `DECCOMBMSD`, `DECCOMBFROM`; for `QUAD`, it also pulls `decDPD.h` lookup tables.
  - Central helper: `decFinalize`, which rounds, detects underflow/overflow/clamping, and encodes back into packed decimal float layout.
  - Conversion APIs: `decFloatFromBCD/Packed/String/Wider`, `decFloatToBCD/Packed/String/EngString/Wider`, plus coefficient/exponent accessors.
- Dependencies: `decCommonSymbols.h`, many format macros from the includer, `DECSTICKYTAB`/`DECPOWERS` from `decContext.c`, and `decDPD.h` for DPD/BCD conversion tables.
- Integration role: this is the format/serialization backbone. `decBasic.c` computes in decoded form and returns through `decFinalize`; user-facing string and packed-decimal interfaces also land here.
- Risks:
  - Included-source design means symbol visibility and macro state must be exactly right.
  - `decFinalize` duplicates rounding logic also seen in `decFloatQuantize`; behavior changes likely need mirrored edits.
  - Manual string parsing/formatting uses tight size assumptions (`DECSTRING`, `DECEMAXD`) and pointer arithmetic.
  - Canonicalization and subnormal/overflow folding depend on subtle exponent/length invariants.
- Study notes:
  - Read `decFinalize` first; it explains the library’s rounding, sticky-bit, overflow, and encoding policy.
  - `decFloatFromString` supports arbitrary-length finite input by truncating to `DECPMAX+1` digits plus sticky information before finalization.
  - `decFloatToString` and `decFloatToEngString` both decode DPD declets directly rather than round-tripping through higher-level decimal structures.
