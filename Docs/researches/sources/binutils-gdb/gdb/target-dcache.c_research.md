# Research: sources/binutils-gdb/gdb/target-dcache.c

Source group: `group-000364-5bc7f47b5537`
Grouped report: `Docs/researches/groups/group-000364-5bc7f47b5537_research.md`

## `sources/binutils-gdb/gdb/target-dcache.c`
- Purpose: per-address-space target memory cache management, plus user-visible toggles for stack/code caching.
- Important symbols/configuration: `target_dcache_aspace_key` stores a `DCACHE` in the `address_space` registry; `target_dcache_init_p/get/get_or_init/invalidate` expose cache lifecycle; `stack_cache_enabled_1`/`stack_cache_enabled` and `code_cache_enabled_1`/`code_cache_enabled` split UI state from effective state to avoid redundant flushes; `maint flush dcache` invalidates the current program space cache.
- Dependencies/integration/risks/study notes: depends on `dcache.h`, `progspace.h`, CLI command APIs, and `current_program_space`; invalidation commands only touch the current address space, so stale cache state in other spaces is possible until they are explicitly flushed or recreated.
