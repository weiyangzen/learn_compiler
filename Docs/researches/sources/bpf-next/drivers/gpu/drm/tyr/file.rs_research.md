# Research: sources/bpf-next/drivers/gpu/drm/tyr/file.rs

Source group: `group-001817-149085429c3c`
Grouped report: `Docs/researches/groups/group-001817-149085429c3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/tyr/file.rs`
- Purpose: DRM file-private state and device-query ioctl handling.
- Key symbols: `TyrDrmFileData`, `DriverFile::open`, `dev_query`.
- Dependencies/integration: writes `GpuInfo` to userspace using `UserSlice`; tied to `PANTHOR_DEV_QUERY` declared in `driver.rs`.
- Risks: only GPU-info query type is supported; userspace-provided size/pointer are trusted to `writer.write()` semantics after type check.
