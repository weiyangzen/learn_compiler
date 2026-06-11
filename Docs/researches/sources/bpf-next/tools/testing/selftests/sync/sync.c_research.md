# Research: sources/bpf-next/tools/testing/selftests/sync/sync.c

Source group: `group-004668-278fd968f7ef`
Grouped report: `Docs/researches/groups/group-004668-278fd968f7ef_research.md`

## `sources/bpf-next/tools/testing/selftests/sync/sync.c`
Purpose: thin user-space wrapper around the kernel sync/sw_sync debugfs and `sync_file` ioctls used by the selftests. Important symbols/config: `sync_wait()`, `sync_merge()`, `sync_fence_size()`, `sync_fence_count_with_status()`, timeline/fence create-destroy helpers, and private `SW_SYNC_IOC_*` definitions plus `struct sw_sync_create_fence_data`. Dependencies/integration: uses `poll(2)`, `fcntl(2)`, `ioctl(2)`, `/sys/kernel/debug/sync/sw_sync`, and `<linux/sync_file.h>`; all higher-level sync tests call into this file. Risks/study notes: `sync_file_info()` does a two-phase ioctl buffer allocation based on kernel-returned `num_fences`; validity checks are FD-based only, and behavior depends on debugfs support/root access.
