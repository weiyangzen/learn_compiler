# Research: sources/bpf-next/include/linux/sync_file.h

Source group: `group-003817-2272506a7e30`
Grouped report: `Docs/researches/groups/group-003817-2272506a7e30_research.md`

## `sources/bpf-next/include/linux/sync_file.h`
- Purpose: interface for exporting `dma_fence` objects as sync file descriptors to userspace.
- Important symbols/config: `struct sync_file` bundles a `file`, waitqueue, fence, callback, and optional user-provided name for merged fences; `POLL_ENABLED` is the local flag bit. Exported helpers create a sync file, retrieve a fence from an fd, and format a name.
- Dependencies/integration: built on `dma-fence`, `dma-fence-array`, file, list, spinlock, and ktime infrastructure; used by graphics/media subsystems implementing explicit synchronization.
- Risks/study notes: actual lifetime rules are not visible here, but the structure shows both fence callbacks and file-facing wait state, so callback/file teardown ordering is important. The fixed 32-byte `user_name` is an ABI-relevant limit for merged-fence naming.
