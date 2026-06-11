# Research: sources/binutils-gdb/sim/avr/sim-main.h

Source group: `group-000594-e73382b89608`
Grouped report: `Docs/researches/groups/group-000594-e73382b89608_research.md`

## `sources/binutils-gdb/sim/avr/sim-main.h`
Purpose: minimal AVR-local umbrella header that re-exports core sim headers.

Important symbols/configuration:
- Includes only:
  - `"sim-basics.h"`
  - `"sim-base.h"`

Dependencies:
- Generic simulator core headers.

Integration role:
- Provides a stable local include path for AVR simulator sources to reach baseline simulator types/macros.

Risks:
- The comment banner says “Moxie Simulator definition,” which is almost certainly a stale copy/paste and can mislead readers.
- No AVR-specific declarations live here despite the filename; consumers must look elsewhere for backend state/API.

Study notes:
- Treat this as an include shim.
- The mismatch between filename and comment is a clue that this file was cloned from another simulator and kept intentionally minimal.
