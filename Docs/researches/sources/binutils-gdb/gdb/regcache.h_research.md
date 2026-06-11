# Research: sources/binutils-gdb/gdb/regcache.h

Source group: `group-000346-1ca21ca3c47e`
Grouped report: `Docs/researches/groups/group-000346-1ca21ca3c47e_research.md`

## `sources/binutils-gdb/gdb/regcache.h`
- Purpose: public declarations for register-cache types, helper APIs, regset mapping, and register-dump support.
- Important symbols:
  - Top-level accessors: `get_thread_regcache`, `get_thread_arch_regcache`, `register_type`, `register_size`.
  - Integer helpers: `regcache_raw_*`, `regcache_cooked_*`, `regcache_write_pc`.
  - `regcache_map_entry` and `REGCACHE_MAP_SKIP` define how external register-set buffers map onto register numbers.
  - `cached_reg_t` is a simple `(num, data)` pair.
- Class structure:
  - `reg_buffer`: owns storage/status and implements raw supply/collect operations.
  - `readable_regcache`: adds raw/cooked read APIs and value construction.
  - `detached_regcache`: read-only concrete buffer.
  - `regcache`: live write-through cache with regset transfer, partial writes, ptid binding.
  - `readonly_detached_regcache`: snapshot cache populated from a cooked-read callback.
  - `register_dump`: base class for formatted register table emitters.
- Dependencies:
  - Uses `array_view`, common regcache abstractions from `gdbsupport`, `function_view`, and target/inferior/thread forward declarations.
- Integration role: shared contract for most register consumers in GDB, including record/replay, target backends, regset loaders, and maintenance diagnostics.
- Risks:
  - API exposes both raw and cooked layers; misuse can bypass pseudo-register semantics or frame invalidation.
  - Lifetime of `ptid` and `inferior *m_inf_for_target_calls` is critical for `regcache`.
- Study notes: this header is dense but maps closely to `regcache.c`; the raw/cooked split is the key conceptual boundary.
