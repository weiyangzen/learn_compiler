# Research: sources/binutils-gdb/gdb/regcache.c

Source group: `group-000346-1ca21ca3c47e`
Grouped report: `Docs/researches/groups/group-000346-1ca21ca3c47e_research.md`

## `sources/binutils-gdb/gdb/regcache.c`
- Purpose: implements GDB’s register cache system, including per-architecture register layout descriptors, read/write semantics for raw and cooked registers, regset transfer, cache invalidation, and self-tests.
- Core data model:
  - `regcache_descr` is per-`gdbarch` metadata cached via `registry<gdbarch>`: register count, sizes, offsets, and types.
  - `reg_buffer` owns byte storage and per-register `register_status`.
  - `readable_regcache` adds read APIs; `detached_regcache` is read-only/no-target-update; `regcache` is the live read-write cache tied to a target/inferior.
  - Global `regcaches` maps `(process_stratum_target*, pid, ptid, arch)` to `regcache` instances.
- Important behavior:
  - `register_type` and `register_size` are optimized lookups into `regcache_descr`.
  - `raw_update` lazily fetches unknown raw registers from the target.
  - `cooked_read` either direct-reads raw registers, uses cached pseudo values, or delegates to `gdbarch_pseudo_register_read(_value)`.
  - `raw_write`/`cooked_write` are write-through: they update target state immediately and invalidate on failure.
  - `read_part`/`write_part` implement partial-register operations via read-modify-write.
  - `save`/`restore` support detached snapshots gated by `save_reggroup` / `restore_reggroup`.
- Cache/invalidation management:
  - `get_thread_arch_regcache` creates one regcache per `(inferior-for-target-calls, ptid, arch)`.
  - `get_thread_regcache` caches current `(target, ptid, arch)` selection in globals for fast lookup.
  - `registers_changed_ptid` selectively drops caches by all targets, target, pid, or ptid and also clears current-thread/frame caches.
  - Observer hooks connect target changes and thread-ptid changes to cache invalidation/update.
- Regset support:
  - `transfer_regset`, `transfer_regset_register`, `regcache_supply_regset`, `regcache_collect_regset`, `regcache_map_supplies` bridge byte buffers and structured registers using `regcache_map_entry`.
  - Handles truncated or padded slot sizes carefully to avoid overflow and preserve zero extension semantics.
- PC helpers:
  - `regcache_read_pc` / `_protected` / `regcache_write_pc` abstract architecture-specific PC access and frame-cache invalidation.
- Self-tests:
  - Validate cache creation/removal, selective invalidation, zero-length compare, cooked read/write semantics across architectures, and PTID update behavior.
- Dependencies:
  - Deeply tied to `gdbarch`, target register fetch/store hooks, inferior/thread switching, frame cache, reggroups, regsets, observer system, and selftest infrastructure.
- Integration role: foundational state-management layer used by record/replay, remote targets, core-file handling, register printing, and architecture pseudo-register code.
- Risks:
  - Global cache maps and current-thread globals make lifetime/selection correctness critical.
  - Pseudo-register behavior varies by architecture and can pull in frame or memory state unexpectedly.
  - Write-through design means user writes are immediate; there is no dirty/commit staging.
  - `register_type()->length()` is assumed to reflect storage size, which couples ABI type metadata to transport/storage layout.
- Study notes:
  - Start with `regcache_descr`, then `reg_buffer`, then `regcache::raw_update/raw_write/cooked_read/cooked_write`.
  - `record-full` depends heavily on `register_size`, `get_thread_regcache`, `regcache_read_pc`, and `cooked_read/cooked_write`.
