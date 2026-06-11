# Research: sources/bpf-next/include/linux/rhashtable-types.h

Source group: `group-003807-90b77a2bb0f1`
Grouped report: `Docs/researches/groups/group-003807-90b77a2bb0f1_research.md`

## `sources/bpf-next/include/linux/rhashtable-types.h`
Purpose: foundational type definitions for the resizable hash table implementation, kept small so other headers can depend on the types without pulling in full algorithms. Important symbols are node types (`rhash_head`, `rhlist_head`), callback typedefs, `struct rhashtable_params`, `struct rhashtable`, `struct rhltable`, and iterator/walker structs. Integration role is to define memory layout and construction parameters consumed by the fuller API in `rhashtable.h` and implementation code. Risks: `head_offset`, `key_offset`, and comparator/hash callback contracts are structural and easy to misconfigure.
