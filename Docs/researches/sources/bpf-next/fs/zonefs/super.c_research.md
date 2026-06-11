# Research: sources/bpf-next/fs/zonefs/super.c

Source group: `group-003709-5b9a51bf9b2c`
Grouped report: `Docs/researches/groups/group-003709-5b9a51bf9b2c_research.md`

## `sources/bpf-next/fs/zonefs/super.c`
- Purpose: zonefs superblock handling, mount option parsing, on-disk super validation, zone discovery/grouping, inode creation, directory lookup/readdir, error recovery, and filesystem registration.
- Important symbols: zone state helpers `zonefs_account_active`, `zonefs_zone_mgmt`, `zonefs_handle_io_error`, inode/super ops, zone-group init `zonefs_init_zgroups`, super read `zonefs_read_super`, mount path `zonefs_fill_super`, fs-context ops and module init/exit.
- Dependencies/config: depends on zoned block APIs, crc32, fs_context parsing, inode cache, sysfs registration, and the `zonefs_super` on-disk ABI in `zonefs.h`.
- Integration role: creates the zonefs namespace model where each zone or aggregated conventional-zone range becomes a file under `cnv/` or `seq/`. It also centralizes runtime repair/remount behavior for IO/zone-condition anomalies.
- Risks: zone grouping for aggregated conventional zones rewrites `zone->len/capacity` during scan; read-only/offline handling mutates inode mode and can shrink visible file size; some mount-option names and flag comments are easy to confuse (`errors=...` modes are packed into bitmask semantics).
- Study notes: follow mount flow as `zonefs_read_super` -> `zonefs_init_zgroups` -> root/zgroup inode creation. `__zonefs_io_error` is the runtime recovery hub.
