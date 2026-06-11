# Research: sources/bpf-next/arch/s390/lib/test_modules.h

Source group: `group-000873-bb6fb12a00f1`
Grouped report: `Docs/researches/groups/group-000873-bb6fb12a00f1_research.md`

## `sources/bpf-next/arch/s390/lib/test_modules.h`
- Purpose: macro metaprogramming support for the “many relocations” module selftest.
- Important symbols: nested `REPEAT_10000` family to expand a callback macro over 0..9999, and `DECLARE_RETURN(i)` declarations for all helper functions.
- Dependencies: consumed by both the test and helper-implementation TU.
- Integration role: generates a large exported symbol surface without hand-writing it.
- Risks: macro-heavy and difficult to debug, but intentionally so for scale.
- Study notes: this file is purely compile-time expansion machinery.
