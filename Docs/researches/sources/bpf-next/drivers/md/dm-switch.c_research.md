# Research: sources/bpf-next/drivers/md/dm-switch.c

Source group: `group-002082-3a4c0c2c6b99`
Grouped report: `Docs/researches/groups/group-002082-3a4c0c2c6b99_research.md`

## `sources/bpf-next/drivers/md/dm-switch.c`
- Purpose: dynamic path-switching DM target for many fixed-size regions mapped to arbitrary backing devices, using a compact bit-packed region table.
- Important symbols: `struct switch_ctx` stores region geometry, bit widths, packed `region_table`, and `path_list`. `switch_region_table_read/write()` implement packed entry access. `switch_get_path_nr()` turns a sector offset into a region index and path choice.
- Constructor/config: `switch_ctr()` parses `<num_paths> <region_size> <num_optional_args> [paths...]`, currently requiring zero optional args, allocates a region table sized to `ti->len / region_size`, and initializes it in round-robin order.
- Runtime behavior: `switch_map()` remaps each bio to the selected path and offset. `switch_prepare_ioctl()` forwards ioctls only through the path for sector 0 and only if size matches exactly.
- Messaging: only `set_region_mappings` is supported. `process_set_region_mappings()` parses compact hex-based updates, including `Rcycle,num` repeat syntax, under a global `message_mutex`.
- Dependencies/integration: target `"switch"` advertises `DM_TARGET_NOWAIT`; uses vmalloc for large region tables and DM table helpers for path parsing and max I/O sizing.
- Risks/study notes: region table writes are not atomic across all architectures, and `switch_get_path_nr()` explicitly guards against torn reads by falling back to path 0. Message parser is performance-tuned but easy to misuse; bounds checks are critical.
