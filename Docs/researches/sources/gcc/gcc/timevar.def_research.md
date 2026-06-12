# Research: sources/gcc/gcc/timevar.def

## Purpose

`timevar.def` is the declarative inventory of GCC timing variables. It does not implement logic itself; instead, it supplies a single macro-driven source of truth for timer identifiers and display names that other files expand into enums, timer metadata, and reports.

## Important APIs/Data Structures

- `DEFTIMEVAR(identifier__, name__)`: the only interface this file exposes.
- Implicit data model:
  - symbolic timer ID, such as `TV_TOTAL`, `TV_PHASE_SETUP`, `TV_TRACER`, or `TV_SYMOUT`
  - human-readable label used in reports
- Semantic categories encoded by convention:
  - `TV_TOTAL` as the overall process timer
  - `"phase ..."` timers as mutually exclusive top-level phases
  - names beginning with `"|"` to mark concurrent timers
  - pass- or subsystem-specific timers for IPA, CFG, SSA, RTL, LTO, diagnostics, and code generation work

## Control Flow

There is no runtime control flow in the file itself. Its role is preprocessor expansion. In `timevar.h`, the file is included to build the `timevar_id_t` enum. In `timevar.cc`, it is included again to initialize `timer::m_timevars[id].name`. The runtime behavior of the timing system therefore depends directly on the ordering and naming conventions established here.

## Dependencies

- Consumers must define `DEFTIMEVAR` before inclusion.
- `timevar.h` and `timevar.cc` are the obvious paired consumers based on their include patterns.
- Timer names carry semantic meaning for `validate_phases` in `timevar.cc`.

## Integration Points

- `TV_TOTAL` anchors normalization and reporting for every other timer.
- `TV_PHASE_*` entries integrate with compiler lifecycle timing such as setup, parsing, optimization/generation, late assembly, streaming, and finalization.
- `TV_TRACER` links this timing catalog to the tracer optimization pass.
- `TV_SYMOUT` links timing to debug/symbol output work in top-level compilation.
- Any new pass that wants first-class timing generally needs a new `DEFTIMEVAR` entry here plus consumer code elsewhere.

## Risks

- Renaming or reclassifying a phase timer can silently break `timevar.cc` validation because that code identifies phases by the literal `"phase "` prefix.
- Reordering entries changes enum values, so generated IDs are stable only as long as consumers recompile together.
- Duplicate or ambiguous names would degrade report clarity because report rows are name-driven.
- The file is large and manually curated; omissions or miscategorized timers can make performance reports misleading even when the timing machinery works correctly.

## Test/Build Signals

- The strongest build signal is whether `timevar.h` can expand this file into a valid enum and whether `timevar.cc` can expand it into name initialization code.
- Runtime signal comes from `-ftime-report` style output: the file directly controls which rows can appear and how they are labeled.
- `validate_phases` in `timevar.cc` is an implicit consistency check on the `TV_PHASE_*` subset defined here.
