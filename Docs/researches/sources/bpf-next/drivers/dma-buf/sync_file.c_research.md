# Research: sources/bpf-next/drivers/dma-buf/sync_file.c

Source group: `group-001258-ba6b3f03d112`
Grouped report: `Docs/researches/groups/group-001258-ba6b3f03d112_research.md`

## `sources/bpf-next/drivers/dma-buf/sync_file.c`
- Purpose: anon-inode `sync_file` implementation that wraps a `dma_fence` as an fd; core paths are `sync_file_create()`, `sync_file_get_fence()`, `sync_file_get_name()`, `sync_file_merge()`, poll support, and ioctls `SYNC_IOC_MERGE`, `SYNC_IOC_FILE_INFO`, `SYNC_IOC_SET_DEADLINE`.
- Dependencies/integration: central userspace fence-fd bridge used by sw-sync and any `dma_fence` producer; relies on fence unwrap/merge helpers, RCU name access, and standard file/poll/ioctl infrastructure. Risks/study notes: file type validation is strict (`f_op` identity), poll callback registration is lazy, and `SYNC_IOC_FILE_INFO` has strict sizing/flag validation with a two-step “count then fetch” pattern.
