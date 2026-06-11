# Research: sources/bpf-next/include/linux/assoc_array.h

Source group: `group-003741-6abdc1c8b840`
Grouped report: `Docs/researches/groups/group-003741-6abdc1c8b840_research.md`

## `sources/bpf-next/include/linux/assoc_array.h`
- Purpose: public API for the generic associative array container used in the kernel.
- Important symbols: `struct assoc_array`, callback table `struct assoc_array_ops`, edit handle `struct assoc_array_edit`, and operations like `assoc_array_find`, `insert`, `delete`, `clear`, `apply_edit`, `gc`, `iterate`, `destroy`.
- Dependencies/integration: available only with `CONFIG_ASSOCIATIVE_ARRAY`; keys are accessed chunkwise with `ASSOC_ARRAY_KEY_CHUNK_SIZE == BITS_PER_LONG`.
- Risks/study notes: mutation is two-phase via `assoc_array_edit`, which hints at RCU-friendly update patterns. Callers must supply correct key/object comparison semantics or tree invariants break logically, not structurally.
