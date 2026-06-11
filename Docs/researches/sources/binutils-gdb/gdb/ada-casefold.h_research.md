# Research: sources/binutils-gdb/gdb/ada-casefold.h

Source group: `group-000275-2f33fe23b95e`
Grouped report: `Docs/researches/groups/group-000275-2f33fe23b95e_research.md`

## `sources/binutils-gdb/gdb/ada-casefold.h`

Purpose: generated Unicode case-fold table for GDB’s Ada support. The file is data-only, marked read-only, and regenerated via `./ada-unicode.py`; it is not a standalone header API.

Important symbols/configuration:
- The body is a flat sequence of 4-integer records like `{start, end, delta_a, delta_b}`.
- Visible ranges cover ASCII, Latin, Greek, Cyrillic, Armenian, Georgian, fullwidth Latin, and other Unicode blocks.
- The representation is compact and arithmetic-driven: many entries are contiguous ranges with constant offsets, while special cases use singleton records and unusual offsets.

Dependencies:
- Build-time dependency on `ada-unicode.py`.
- Runtime dependency on some surrounding consumer that defines the record type / array and interprets these tuples; this file itself provides only initializer fragments.

Integration role:
- Supports Ada-oriented case-insensitive handling over UTF-32 code points inside GDB.
- Because the file is only raw table entries, it is likely included into a larger table definition rather than compiled alone.

Risks:
- Manual edits will be overwritten on regeneration.
- The consumer must interpret the 4-field encoding exactly; any mismatch corrupts folding behavior silently.
- The visible format encodes numeric remappings, not arbitrary multi-code-point expansions, so any full Unicode folding behavior beyond simple mapped code points would need separate handling.

Study notes:
- Treat this as generated ABI-like data: review the generator and the consumer together, not this file in isolation.
- The strongest semantic clues are the comments and the regular offset patterns, especially ASCII `{65, 90, 0, 32}` / `{97, 122, -32, 0}`.
