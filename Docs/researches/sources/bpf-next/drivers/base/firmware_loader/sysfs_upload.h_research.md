# Research: sources/bpf-next/drivers/base/firmware_loader/sysfs_upload.h

Source group: `group-001054-89e09c621558`
Grouped report: `Docs/researches/groups/group-001054-89e09c621558_research.md`

## `sources/bpf-next/drivers/base/firmware_loader/sysfs_upload.h`
- Purpose: private upload-state definitions.
- Important symbols: `enum fw_upload_prog` and `struct fw_upload_priv`.
- Dependencies: `sysfs.h`, `struct fw_upload_ops`, `struct fw_upload_err`, workqueue and mutex primitives via included headers.
- Integration role: the per-upload state container consumed by `sysfs_upload.c`.
- Risks / study notes: progress and error tracking are separate (`progress`, `err_progress`, `err_code`) so userspace can see where failure occurred, not just that it failed.
