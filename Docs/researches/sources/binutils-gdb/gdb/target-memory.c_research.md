# Research: sources/binutils-gdb/gdb/target-memory.c

Source group: `group-000365-300f52de40f4`
Grouped report: `Docs/researches/groups/group-000365-300f52de40f4_research.md`

## `sources/binutils-gdb/gdb/target-memory.c`

Purpose: implements block-oriented memory writes that respect target memory maps, especially flash erase/program behavior and optional preservation of partially overwritten flash pages.

Important symbols/configuration:
- Request utilities: `compare_block_starting_address`, `claim_memory`, `split_regular_and_flash_blocks`.
- Flash geometry helpers: `block_boundaries`, `blocks_to_erase`.
- Preservation analysis: `compute_garbled_blocks` computes erased-but-not-rewritten spans.
- Main API: `target_write_memory_blocks(requests, preserve_flash_p, progress_cb)`.

Dependencies:
- Target memory map: `lookup_mem_region`, `mem_region`, `MEM_FLASH`, blocksize metadata.
- Target I/O hooks: `target_read_memory`, `target_write_with_progress`, `target_flash_erase`, `target_flash_done`.
- Inferior target selection via `current_inferior()->top_target()`.

Integration role:
- Used for higher-level “load”-style operations that may target both RAM and flash.
- Splits writes by region type, optionally reads back preserved flash padding, erases required flash pages, then writes RAM and flash through different target objects.

Risks:
- Code asserts `request.end != 0`; top-of-address-space wraparound writes are explicitly unsupported.
- `split_regular_and_flash_blocks` and `compute_garbled_blocks` are quadratic-ish in region/block counts; acceptable for typical small request sets but not optimized.
- If preserve mode is off, partially covered flash pages outside explicit writes are silently discarded after erase.
- Regular-memory partial write failures return `-1`, while flash write failures raise `error`; failure handling is not uniform.

Study notes:
- Preservation works by synthesizing extra flash write requests populated from `target_read_memory` before erase.
- Flash erases are merged per contiguous affected erase-block ranges, not per original write request.
