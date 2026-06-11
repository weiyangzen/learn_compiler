# Research: sources/bpf-next/fs/ecryptfs/file.c

Source group: `group-003562-6a4e9e358027`
Grouped report: `Docs/researches/groups/group-003562-6a4e9e358027_research.md`

## `sources/bpf-next/fs/ecryptfs/file.c`
- Purpose: file and directory `file_operations` for the eCryptfs upper layer.
- Important symbols/configuration: read wrappers `ecryptfs_read_update_atime()` and `ecryptfs_splice_read_update_atime()`, directory decode path `ecryptfs_filldir()`/`ecryptfs_readdir()`, metadata bootstrapping in `read_or_initialize_metadata()`, main open path `ecryptfs_open()`, directory open path `ecryptfs_dir_open()`, and exported ops tables `ecryptfs_main_fops` / `ecryptfs_dir_fops`.
- Dependencies: generic VFS read/write/splice helpers, lower-file reference helpers (`ecryptfs_get_lower_file()` / `ecryptfs_put_lower_file()`), filename decode helper, and mount/inode crypto state from the shared header.
- Integration role: this is the entry point for normal userspace file IO. It ensures the lower file is open, metadata is read or initialized, upper atime changes are mirrored down, and encrypted filenames are decoded during directory iteration.
- Risks: plaintext passthrough mode masks metadata-read failures and clears encrypted-state flags, so behavior changes substantially by mount option; open-time policy application is currently hardwired to set `ECRYPTFS_POLICY_APPLIED | ECRYPTFS_ENCRYPTED`; lower RO files reject upper writable opens.
- Study notes: `ecryptfs_filldir()` intentionally hides `-EINVAL` decode failures to tolerate plaintext lower dentries like `lost+found` under filename-encrypted mounts.
