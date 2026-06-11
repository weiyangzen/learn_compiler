# Research: sources/binutils-gdb/sim/m32r/dv-m32r_cache.c

Source group: `group-000622-08ee947958c3`
Grouped report: `Docs/researches/groups/group-000622-08ee947958c3_research.md`

## `sources/binutils-gdb/sim/m32r/dv-m32r_cache.c`
Purpose: minimal hardware device model for cache-control MMIO registers relevant to simulator scache flushing.

Important symbols/configuration: `cris_io_write_buffer` handles writes to `MSPR_ADDR` and `MCCR_ADDR`; if purge bits (`MSPR_PURGE`, `MCCR_CP`) are set and `WITH_SCACHE` is enabled, it calls `scache_flush(sd)`. `attach_regs` requires a `"reg"` property and attaches the device into the parent bus address space. `dv_m32r_cache_descriptor` registers the device name `"m32r_cache"` and finish hook.

Dependencies: uses simulator/hardware framework APIs from `sim-main.h` and `hw-main.h`; address constants come from `dv-m32r_cache.h`. The device only has write-side behavior.

Integration role: this lets board/device configuration expose cache control addresses so guest code can invalidate simulator-side instruction/data cache overlays. `local.mk` includes it through `%C%_SIM_EXTRA_HW_DEVICES`.

Risks: function name `cris_io_write_buffer` looks copied from another target, which can mislead maintenance. The device state struct is empty, so all behavior is implicit. Reads and unsupported control bits are ignored. The `"reg"` property validation message says “three addr/size entries” although the code only fetches index `0`, suggesting stale/shared wording.

Study notes: this is a thin MMIO adapter, not a cache implementation. The interesting part is how device writes trigger simulator infrastructure (`scache_flush`) rather than emulating register state.
