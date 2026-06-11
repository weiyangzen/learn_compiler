# Research: sources/binutils-gdb/libdecnumber/decBasic.c

Source group: `group-000518-fe35c591fc6c`
Grouped report: `Docs/researches/groups/group-000518-fe35c591fc6c_research.md`

## `sources/binutils-gdb/libdecnumber/decBasic.c`
- Purpose: shared arithmetic core for fixed-size decimal floating types `decDouble` and `decQuad`; it is included after `decCommon.c` and provides most public arithmetic/value APIs plus local helpers.
- Important symbols/configuration:
  - Compile-time gates: `SINGLE/DOUBLE/QUAD`, `DECUSE64`, `DECLITEND`, `DECPMAX`, `DECLETS`, `DECWORDS`.
  - Local helpers: `decCanonical`, `decDivide`, `decFiniteMultiply`, `decInfinity`, `decInvalid`, `decNaNs`, `decNumCompare`, `decToIntegral`, `decToInt32`.
  - Public entry points visible here include `decFloatAdd`, `decFloatMultiply`, `decFloatFMA`, `decFloatDivide*`, `decFloatCompare*`, logical digit ops, quantization/reduction, nextafter-style helpers, and integer conversion wrappers.
- Dependencies: relies heavily on macros/tables defined earlier in the include chain (`DFWORD`, `GETCOEFF*`, `DECCOMB*`, `BIN2DPD`, `DPD2BIN`, `DECSTICKYTAB`, `DECPOWERS`) and on `decFinalize` from `decCommon.c`; status/rounding semantics come from `decContext`.
- Integration role: this is the numeric execution engine sitting between raw IEEE 754 decimal encoding and final packing. Most operations decode coefficients to BCD or base-`10^9`, perform arithmetic, then normalize/round through `decFinalize`.
- Risks:
  - Extremely macro- and layout-dependent; correctness hinges on compile-time constants and exact buffer sizing.
  - Separate 32-bit and 64-bit arithmetic paths in division/multiplication increase maintenance risk.
  - Endian-specific BCD add/subtract paths and pointer-heavy complement logic are easy to break.
  - Many routines mutate `set->status` directly and temporarily override `set->round`; callers must tolerate that contract.
- Study notes:
  - `decFloatAdd` has a notable fast path for same-sign, same-exponent, no-overflow addition, and a slower BCD path for alignment/complement arithmetic.
  - `decDivide` is long-division in base `10^9`, with quotient later converted back to BCD for rounding/remainder handling.
  - `decFiniteMultiply` uses lazy carry resolution, then converts the base-`10^9` accumulator to BCD before finalize.
