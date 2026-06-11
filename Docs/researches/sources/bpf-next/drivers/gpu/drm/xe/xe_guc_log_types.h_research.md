# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_log_types.h

Source group: `group-001837-ad4142c82cdf`
Grouped report: `Docs/researches/groups/group-001837-ad4142c82cdf_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_log_types.h`
Purpose: state definitions for the live log object and captured snapshots. Important symbols: `struct xe_guc_log_snapshot` (chunked host copy plus firmware/version/timestamp metadata) and `struct xe_guc_log` (verbosity level, BO, per-buffer overflow stats). Dependencies/integration: shared by log capture/printing code and any consumer that stores or forwards snapshots. Risks/study notes: `copy` is `void **` chunk storage rather than one flat blob, so consumers must go through helper routines rather than assume contiguous memory.
