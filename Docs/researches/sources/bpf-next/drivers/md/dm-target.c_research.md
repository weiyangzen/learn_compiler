# Research: sources/bpf-next/drivers/md/dm-target.c

Source group: `group-002082-3a4c0c2c6b99`
Grouped report: `Docs/researches/groups/group-002082-3a4c0c2c6b99_research.md`

## `sources/bpf-next/drivers/md/dm-target.c`
- Purpose: target-type registry plus built-in `"error"` wildcard target implementation.
- Registry layer: `_targets` list protected by `_lock`; `dm_get_target_type()` optionally autoloads `dm-<name>` modules via `request_module()`, `dm_register_target()`/`dm_unregister_target()` manage global registration, and `dm_target_iterate()` exposes enumeration.
- Error target: `io_err_ctr()` optionally accepts a backing device and start sector solely to inherit limits and zoned reporting behavior; `io_err_map()` and `io_err_clone_and_map_rq()` always return `DM_MAPIO_KILL`.
- Important symbols: `struct io_err_c` holds optional backing device context; target methods include `iterate_devices`, `io_hints`, `direct_access`, and zoned `report_zones` when configured.
- Integration role: `"error"` is marked `DM_TARGET_WILDCARD | DM_TARGET_ZONED_HM | DM_TARGET_PASSES_INTEGRITY`, so table code may treat it specially when reasoning about wildcard tables or zoned capability.
- Risks/study notes: unregistering an unknown target is fatal (`BUG()`); the built-in target intentionally advertises discard support via `num_discard_bios = 1` with `discards_supported = true` so discards fail consistently rather than surfacing `-EOPNOTSUPP`.
