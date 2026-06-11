# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_debugfs.h

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_debugfs.h`
- Purpose: exported debugfs init hook with `CONFIG_DEBUG_FS` stub.
- Important symbols: `ivpu_debugfs_init(struct ivpu_device *vdev)`.
- Dependencies/integration: keeps callers unconditional while removing code when debugfs is disabled.
- Risks/study notes: no-op stub means probe still succeeds without debugfs; consumers must not expect entries to exist.
