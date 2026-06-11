# Research: sources/binutils-gdb/gdb/trad-frame.c

Source group: `group-000396-29a7bdaa25fe`
Grouped report: `Docs/researches/groups/group-000396-29a7bdaa25fe_research.md`

## `sources/binutils-gdb/gdb/trad-frame.c`
Implements GDB’s “traditional” frame cache for prologue-based unwinding: allocate a per-frame `trad_frame_cache`, record how previous-frame registers were saved, and expose helpers to recover them as `value *`. Core symbols are `trad_frame_cache_zalloc`, `trad_frame_alloc_saved_regs`, the `trad_frame_set_reg_*` family, and `trad_frame_get_prev_register`; `trad_frame_set_reg_regmap` is the most ABI-relevant path because it interprets register save layouts via `regcache_map_entry`, target memory reads, register sizes, and endianness. Dependencies include `frame`, `frame-unwind`, `gdbarch`, `target`, `regcache`, and integer extraction helpers, so this code sits directly between architecture-specific unwinders and generic previous-register materialization. Main risks are silent partial recovery when memory reads fail, subtle slot-size/register-size mismatches, and reliance on default initialization to `REALREG` for backward compatibility; study this together with `trad-frame.h` and callers that populate the cache.
