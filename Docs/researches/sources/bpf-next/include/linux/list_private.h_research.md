# Research: sources/bpf-next/include/linux/list_private.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/list_private.h`
- Purpose: private-member equivalent of `list.h` traversal/entry macros for objects whose embedded `list_head` is not publicly accessible.
- Important symbols: `list_private_entry`, `list_private_first_entry`, `list_private_next_entry`, and the full family of `list_private_for_each_entry*` traversal macros.
- Dependencies/integration: depends on `ACCESS_PRIVATE` from compiler support and standard `list.h`; computes offsets with `__list_private_offset`.
- Risks/study notes: this is macro-heavy and type-sensitive; it preserves encapsulation but still assumes stable object layout and correct private-member naming passed to `ACCESS_PRIVATE`.
