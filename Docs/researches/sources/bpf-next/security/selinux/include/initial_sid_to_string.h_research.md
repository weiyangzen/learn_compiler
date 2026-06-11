# Research: sources/bpf-next/security/selinux/include/initial_sid_to_string.h

Source group: `group-004200-b9ec141445a4`
Grouped report: `Docs/researches/groups/group-004200-b9ec141445a4_research.md`

## `sources/bpf-next/security/selinux/include/initial_sid_to_string.h`
- Purpose: static mapping from initial SID numeric slots to policy string names.
- Important symbols: `initial_sid_to_string[]`.
- Dependencies: `stddef.h` only.
- Integration role: lookup table for built-in initial SIDs such as `kernel`, `unlabeled`, `file`, `init`, `any_socket`, and `devnull`.
- Risks: sparse entries are deliberately `NULL`; callers must not assume every index has a printable name.
- Study notes: this table reflects fixed initial SID numbering and should stay synchronized with `flask` definitions.
