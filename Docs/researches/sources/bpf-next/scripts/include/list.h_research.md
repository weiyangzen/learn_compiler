# Research: sources/bpf-next/scripts/include/list.h

Source group: `group-004188-4070d1a51504`
Grouped report: `Docs/researches/groups/group-004188-4070d1a51504_research.md`

## `sources/bpf-next/scripts/include/list.h`
Purpose: Linux-style intrusive doubly linked list and hashed singly linked list helpers for host-side programs. Important symbols include `container_of`, `list_add/list_del/list_move*`, `list_for_each_entry*`, `hlist_add_head`, `hlist_del_init`, and `hlist_for_each_entry*`; poison pointers help catch use-after-delete in debug scenarios. It depends on `stddef.h` and local `list_types.h`, and uses GCC/Clang extensions like `typeof`, statement expressions, and `__builtin_types_compatible_p`. Integration role: Kconfig menus, choices, and hash buckets all use these primitives. Risks/study notes: iteration macros assume non-empty lists in some cases (`list_first_entry`), misuse after `list_del()` leaves poisoned links, and portability outside GNU-family compilers is poor.
