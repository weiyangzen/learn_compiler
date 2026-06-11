# Research: sources/bpf-next/drivers/scsi/megaraid/megaraid_sas_debugfs.c

Source group: `group-003233-871f7bbceec2`
Grouped report: `Docs/researches/groups/group-003233-871f7bbceec2_research.md`

## `sources/bpf-next/drivers/scsi/megaraid/megaraid_sas_debugfs.c`

Purpose: optional `CONFIG_DEBUG_FS` support for MegaRAID, mainly exposing a Fusion adapter’s driver RAID map via debugfs.

Important symbols/configuration:
- Global root dentry: `megasas_debugfs_root`.
- Read plumbing: `megasas_debugfs_read()` uses `simple_read_from_buffer()` on a per-open buffer descriptor.
- Open hook `megasas_debugfs_raidmap_open()` binds `fusion->ld_drv_map[instance->map_id & 1]` and `fusion->drv_map_sz` into a transient debug buffer.
- Lifecycle helpers exported to the main driver: `megasas_init_debugfs()`, `megasas_exit_debugfs()`, `megasas_setup_debugfs()`, `megasas_destroy_debugfs()`.
- Per-adapter tree is `megaraid_sas/scsi_hostN/raidmap_dump`.

Dependencies/integration role:
- Builds on debugfs plus `megaraid_sas_fusion.h`/`megaraid_sas.h` data structures.
- Only meaningful for Fusion adapters (`instance->ctrl_context` present); base driver calls setup/destroy from probe/remove and global init/exit.
- Exposes internal map memory directly from driver-owned structures rather than generating a formatted dump.

Risks:
- Visible type mismatch: `megasas_debugfs_raidmap_open()` allocates `struct megasas_debugfs_buffer`, but `megasas_debugfs_release()` declares `struct megasas_debug_buffer *debug`. If those are not aliases in headers, this is a compile-time bug.
- The file exposes raw in-memory RAID map bytes with no stability or versioning guarantee; consumers must already know the binary layout.
- Open stores a live pointer into `fusion->ld_drv_map`; readers rely on that memory remaining valid across map swaps/reset/remove.

Study notes:
- This file is intentionally thin; nearly all semantics come from the map layout maintained elsewhere.
- The debugfs API contract is “binary snapshot by pointer/length”, not a textual diagnostic interface.
- The `#else` stubs keep callers unconditional, so debugfs integration in the base driver does not need `#ifdef` guards.
