# Research: sources/binutils-gdb/libdecnumber/decExcept.c

Source group: `group-000519-439e864dd418`
Grouped report: `Docs/researches/groups/group-000519-439e864dd418_research.md`

## `sources/binutils-gdb/libdecnumber/decExcept.c`
- Purpose: minimal test support for decimal floating-point exception handling.
- Important symbols/config: static global `__dfp_except_flags`; functions `__dfp_clear_except`, `__dfp_test_except`, `__dfp_raise_except`.
- Dependencies: `fenv.h`, `dconfig.h`, `decContext.h`, `decExcept.h`.
- Integration role: substitutes for real floating-point environment handling during libgcc/libdecnumber testing; `DFP_HANDLE_EXCEPTIONS` in the header routes exception signaling here.
- Risks: explicitly “not sufficient for real use”; global state is process-wide and not thread-safe; no interaction with host `fenv` beyond reusing flag constants; no masking/trapping semantics.
- Study notes: this is a shim, not a full IEEE exception implementation. Treat it as harness support, not production runtime behavior.
