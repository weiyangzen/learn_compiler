# Research: sources/binutils-gdb/libdecnumber/decNumberLocal.h

Source group: `group-000520-7473677e8820`
Grouped report: `Docs/researches/groups/group-000520-7473677e8820_research.md`

## `sources/binutils-gdb/libdecnumber/decNumberLocal.h`
- Purpose: internal tuning/types/macros shared across decNumber and decFloat implementations; this is the core private portability layer.
- Important symbols/configuration: endianness via `DECLITEND` from `WORDS_BIGENDIAN`; perf/debug toggles `DECUSE64`, `DECCHECK`, `DECALLOC`, `DECTRACE`, `DECBUFFER`; internal aliases like `Unit`, `uInt`, `Long`; size helpers `D2U`, `D2N`, `MSUDIGITS`.
- Dependencies/integration: depends on `dconfig.h`, `decNumber.h`, and DPD-related symbol headers; exports extern lookup tables (`DECPOWERS`, `DPD2BIN`, `BIN2DPD`, etc.) used by packed/DPD encoders and decFloat code.
- Risks/study notes: many macros require caller-provided temporaries (`uiwork`, `uswork`), so reuse inside the same expression is unsafe; compile-time range checks tie this header tightly to `decContext` constants; format-specific macros under `DECPMAX` drive most fixed-precision decoding logic.
