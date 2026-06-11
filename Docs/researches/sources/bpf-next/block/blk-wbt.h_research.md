# Research: sources/bpf-next/block/blk-wbt.h

Source group: `group-000965-024a9e914a9c`
Grouped report: `Docs/researches/groups/group-000965-024a9e914a9c_research.md`

## `sources/bpf-next/block/blk-wbt.h`
- Small public header for WBT control. It exposes `wbt_init_enable_default()`, `wbt_enable_default()`, `wbt_disable_default()`, `wbt_get_min_lat()`, `wbt_disabled()`, and `wbt_set_lat()`.
- Compile-time behavior is important: under `CONFIG_BLK_WBT=n`, nearly everything becomes an inline no-op, so callers do not need `#ifdef`s.
- Integration role is mainly queue lifecycle and sysfs/control-plane support rather than algorithm definition.
- Study note: this header tells you which WBT entry points are intended for use outside `blk-wbt.c`; all adaptive logic remains private.
