# Research: sources/binutils-gdb/gold/ehframe.h

Source group: `group-000432-50e17de3a70a`
Grouped report: `Docs/researches/groups/group-000432-50e17de3a70a_research.md`

## `sources/binutils-gdb/gold/ehframe.h`
Purpose: declarations for `.eh_frame` optimization and `.eh_frame_hdr` generation.

Important symbols/configuration:
- `Eh_frame_hdr` stores recorded FDE offsets and has helpers for translating them into sorted PC/FDE address pairs.
- `Fde`, `Post_fde`, `Cie`, `Eh_frame` declare the data model and write/layout entry points.
- `Eh_frame::Eh_frame_section_disposition` makes parsing outcomes explicit: empty, unrecognized, optimizable, end-marker.

Dependencies:
- `output.h`, `merge.h`, STL containers/maps/sets.

Integration role:
- Connects unwind-section parsing with generic output-section and merge-mapping infrastructure.

Risks:
- Data structures rely on pointer identity plus ordered comparison of `Cie` contents; lifetime/ownership must remain stable after insertion into sets/vectors.
- `Fde` uses a union keyed indirectly by `object_ == NULL`, so constructor/call-site discipline matters.

Study notes:
- The header exposes the architecture cleanly; it is a good guide before diving into the parser in `ehframe.cc`.
