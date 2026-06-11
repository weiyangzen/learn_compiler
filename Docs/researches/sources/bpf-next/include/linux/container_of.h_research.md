# Research: sources/bpf-next/include/linux/container_of.h

Source group: `group-003750-ec59db889528`
Grouped report: `Docs/researches/groups/group-003750-ec59db889528_research.md`

## `sources/bpf-next/include/linux/container_of.h`
Purpose: canonical member-to-container casting helpers with stronger type checking and const-preserving variant.

- Important symbols: `typeof_member`, `container_of()`, `container_of_const()`.
- Dependencies: `build_bug.h`, `stddef.h`, `__same_type`, `offsetof`.
- Integration role: one of the kernel’s core metaprogramming helpers, used throughout intrusive data structures.
- Risks: `container_of()` intentionally drops `const` and the comment warns against new use when `container_of_const()` is possible. Pointer/member type mismatch is caught with `static_assert`, but `void *` still bypasses checking.
- Study notes: this header isolates the modern checked definitions; older code often included similar macros from other headers.
