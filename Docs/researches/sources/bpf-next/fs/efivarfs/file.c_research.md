# Research: sources/bpf-next/fs/efivarfs/file.c

Source group: `group-003563-2625d678d197`
Grouped report: `Docs/researches/groups/group-003563-2625d678d197_research.md`

## `sources/bpf-next/fs/efivarfs/file.c`
- Purpose: file operations for individual EFI variables: open/read/write/release.
- Important symbols: `efivarfs_file_write()`, `efivarfs_file_read()`, `efivarfs_file_open()`, `efivarfs_file_release()`, and `efivarfs_file_operations`.
- Dependencies/integration: each file’s `private_data` is an `efivar_entry`. Writes decode leading `u32 attributes`, validate against `EFI_VARIABLE_MASK`, then use `efivar_entry_set_get_size()`. Reads fetch attributes + payload from firmware and expose them as file contents.
- Risks: zero-length inode size is overloaded as “deleted/uncommitted” state and triggers recursive removal on final release; races are handled with inode lock plus `open_count`/`removed`, but semantics are delicate. Reads are rate-limited per user with sleep-looping.
- Study notes: on-disk file format exposed to userspace is not raw variable payload alone; it is `[attributes][data]`. A successful delete is represented by setting inode size to 0 and removing the dentry on last close.
