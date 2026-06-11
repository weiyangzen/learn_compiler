# Research: sources/bpf-next/drivers/md/dm-vdo/message-stats.c

Source group: `group-002088-dea1fb549f9f`
Grouped report: `Docs/researches/groups/group-002088-dea1fb549f9f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/message-stats.c`
- Purpose: formats VDO runtime statistics and configuration into text buffers.
- Important symbols/config:
  - Primitive writers: `write_u64/u32/u8`, `write_bool`, `write_string`, `write_block_count_t`.
  - Structured writers for allocator, journal, packer, slab, block map, hash lock, error, bio, memory, index, and top-level `vdo_statistics`.
  - Entry points: `vdo_write_stats`, `vdo_write_config`.
- Dependencies/integration:
  - Consumes `vdo_fetch_statistics`, `vdo->states.vdo.config`, index configuration enums, and memory/index statistics structs.
- Risks:
  - Output is hand-rolled and JSON-like but not strict JSON: unquoted keys/strings and spacing are custom.
  - Writers decrement `maxlen` based on `scnprintf`; callers must provide adequate buffers, though truncation remains safe.
- Study notes:
  - `write_index_memory()` special-cases some enum values into fractional GB strings (`0.25`, `0.50`, `0.75`).
  - `vdo_write_stats()` allocates a temporary `struct vdo_statistics` instead of writing in place from live state.
