# Research: sources/bpf-next/include/linux/lockdep_types.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/lockdep_types.h`
- Purpose: type definitions and enums underpinning lockdep internals and per-lock metadata layout.
- Important symbols: wait/lock type enums, `struct lock_class_key`, `lock_class`, `lockdep_map`, `held_lock`, optional lock-stat structs, and limits like `MAX_LOCKDEP_SUBCLASSES`, `MAX_LOCKDEP_KEYS`.
- Dependencies/integration: consumed by lockdep core and embedded into lock primitives across the kernel; shrinks to empty structs when `CONFIG_LOCKDEP` is disabled.
- Risks/study notes: layout comments matter because some code zeroes from the `key` field onward; `held_lock` packs many bitfields, so ABI/layout assumptions are internal and config-sensitive.
