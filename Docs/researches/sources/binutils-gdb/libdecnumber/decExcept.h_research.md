# Research: sources/binutils-gdb/libdecnumber/decExcept.h

Source group: `group-000519-439e864dd418`
Grouped report: `Docs/researches/groups/group-000519-439e864dd418_research.md`

## `sources/binutils-gdb/libdecnumber/decExcept.h`
- Purpose: header for the temporary decimal exception shim.
- Important symbols/config: `DFP_EXCEPTIONS_ENABLED 1`; `DFP_HANDLE_EXCEPTIONS(A)` macro forwards directly to `__dfp_raise_except(A)`; declarations for clear/test/raise helpers.
- Dependencies: `fenv.h`, `dconfig.h`, `decContext.h`.
- Integration role: gives decimal code a compile-time hook for exception signaling without binding to a full runtime facility.
- Risks: the macro interface always enables exception handling and does not model host-specific trap control or environment save/restore.
- Study notes: this abstraction boundary is very thin; most behavior is in callers deciding which `fenv`-style flags to pass.
