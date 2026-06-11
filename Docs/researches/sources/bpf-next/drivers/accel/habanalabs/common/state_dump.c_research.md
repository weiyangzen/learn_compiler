# Research: sources/bpf-next/drivers/accel/habanalabs/common/state_dump.c

Source group: `group-000981-d5d2b372ef05`
Grouped report: `Docs/researches/groups/group-000981-d5d2b372ef05_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/common/state_dump.c`
- Purpose: builds a textual state dump of sync objects, monitors, and fences into a dynamically resized `vmalloc` buffer, then publishes it through debugfs.
- Important symbols: `hl_format_as_binary`, `hl_snprintf_resize`, `hl_state_dump`, `hl_state_dump_print_syncs`, `hl_state_dump_print_monitors`, `hl_state_dump_print_fences`, plus the name/map lookup helpers.
- Dependencies/config: driven by `hdev->state_dump_specs.props` and `state_dump_specs.funcs` callbacks (`gen_sync_to_engine_map`, `monitor_valid`, `print_single_monitor`, `print_fences_single_engine`), plus hash tables for sync/monitor naming and a debugfs sink `hl_debugfs_set_state_dump()`.
- Integration role: generic formatting/collection layer; ASIC code provides register addresses, counts, and formatting logic through `state_dump_specs`.
- Risks: `hl_snprintf_resize()` performs `*buf + *offset` even when `*buf == NULL`, relying on zero-sized `vsnprintf`; that is a fragile pattern. Several newline-only `hl_snprintf_resize()` calls ignore return codes. The code uses signed `s64` base addresses because some spec offsets may be negative.
- Study notes: sync-to-engine mapping is keyed by sync-object address, not sync ID. This file is mostly glue; the real hardware meaning comes from `state_dump_specs`.
