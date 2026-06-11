# Research: sources/binutils-gdb/libdecnumber/decContext.c

Source group: `group-000518-fe35c591fc6c`
Grouped report: `Docs/researches/groups/group-000518-fe35c591fc6c_research.md`

## `sources/binutils-gdb/libdecnumber/decContext.c`
- Purpose: implementation of the decimal arithmetic context object: defaults, rounding mode access, status/trap handling, endian self-test, and status-string conversion.
- Important symbols/configuration:
  - Exported constants: `DECSTICKYTAB` (reround/sticky mapping) and `DECPOWERS`.
  - Context lifecycle and status APIs: `decContextDefault`, `decContextSetStatus`, `decContextSetStatusQuiet`, clear/save/restore/test helpers, rounding getters/setters.
  - String/status mapping: `decContextSetStatusFromString*`, `decContextStatusToString`.
  - Endian probe: `decContextTestEndian`, backed by local `LITEND`.
- Dependencies: standard `string.h`, optional `stdio.h`, plus local project headers `dconfig.h`, `decContext.h`, `decNumberLocal.h`; uses `raise(SIGFPE)` for traps.
- Integration role: supplies the shared execution context consumed throughout `decCommon.c` and `decBasic.c`; arithmetic code reads `round` and ORs/raises status bits through this API contract.
- Risks:
  - Trap behavior is process-visible: `decContextSetStatus` may raise `SIGFPE`.
  - The implementation assumes only `status` and `round` are touched by fixed-size arithmetic, which is easy to violate if callers expect full-context semantics.
  - String-to-status mapping is exact-string based and returns `NULL` for unknown/multiple conditions.
- Study notes:
  - `DECSTICKYTAB` is a key cross-file dependency used by rounding paths in `decCommon.c` and `decBasic.c`.
  - `decContextDefault` shows the intended IEEE defaults for decimal32/64/128 and is the clearest place to confirm precision/exponent/clamp policy.
