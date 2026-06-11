# Research: sources/bpf-next/fs/smb/client/winucase.c

Source group: `group-003667-13c604b80dd5`
Grouped report: `Docs/researches/groups/group-003667-13c604b80dd5_research.md`

## `sources/bpf-next/fs/smb/client/winucase.c`
- Purpose: implements Windows-compatible Unicode uppercasing through static lookup tables derived from Microsoft’s case-mapping data.
- Important symbols/configuration: many `t2_xx[256]` second-level tables, a sparse `toplevel[256]` indexed by the high byte, and `cifs_toupper()` which does a two-stage lookup and falls back to the input code point when no mapping exists.
- Dependencies: only `linux/nls.h` is included here; the implementation is self-contained data + lookup logic.
- Integration role: provides SMB/Windows semantics for case-insensitive pathname handling and comparisons, instead of relying on generic libc/kernel Unicode rules.
- Risks: the mapping is a static snapshot of Windows case tables, so behavior only matches the encoded dataset, not any newer Windows revisions. Characters outside populated ranges or without mappings are returned unchanged by design.
- Study notes: the two-level table keeps lookup O(1) while avoiding a full dense 64K table. The visible implementation is straightforward once you see `idx = high byte -> table -> low byte`.
