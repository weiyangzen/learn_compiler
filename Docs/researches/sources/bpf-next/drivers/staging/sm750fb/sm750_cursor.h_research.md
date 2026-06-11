# Research: sources/bpf-next/drivers/staging/sm750fb/sm750_cursor.h

Source group: `group-003351-88a151c3b4ec`
Grouped report: `Docs/researches/groups/group-003351-88a151c3b4ec_research.md`

## `sources/bpf-next/drivers/staging/sm750fb/sm750_cursor.h`
- Purpose: public prototypes for hardware cursor helpers.
- Important symbols/configuration: declarations for enable/disable, size/position, color, and the two data upload routines.
- Dependencies: requires `struct lynx_cursor` and kernel integer types from including translation units.
- Integration role: small interface layer between fbdev cursor handling and low-level cursor MMIO programming.
- Risks: no comments distinguishing `set_data` versus `set_data2`, so callers must know which encoding they need.
- Study notes: actual register semantics live in the `.c`; this header is a minimal export surface.
