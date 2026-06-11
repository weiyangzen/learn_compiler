# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_migrate.h

Source group: `group-001840-0e26f3e08653`
Grouped report: `Docs/researches/groups/group-001840-0e26f3e08653_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_migrate.h`
- Purpose: public interface for the migration layer and PT-update callback contract.
- Important symbols/configuration: `enum xe_migrate_copy_dir`; `struct xe_migrate_pt_update_ops` with `populate`, `clear`, `pre_commit`; `struct xe_migrate_pt_update` carrying VMA ops, jobs, and tile id; exported entry points for copy, resolve, clear, PT updates, VRAM migration, CCS RW setup, wait, and job-lock helpers.
- Dependencies/integration/risks: this header is the bridge between VM/bind code and the migrate engine; the callback API assumes callers understand whether updates are CPU-side or GPU-side and whether synchronization must flow through `job`/TLB invalidation jobs.
