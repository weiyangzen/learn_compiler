# Research: sources/bcc/tools/filelife.py

Source group: `group-000079-ccdddd6e3371`
Grouped report: `Docs/researches/groups/group-000079-ccdddd6e3371_research.md`

## `sources/bcc/tools/filelife.py`
Purpose: trace lifespan of short-lived files from creation to successful unlink, reporting deleter and age.
Important symbols/config: `birth` maps `dentry* -> create_ts`; `unlink_data` caches pending unlink event until return; creation can come from `vfs_create`, `security_inode_create`, or `vfs_open` with `FMODE_CREATED`; unlink/create signatures are patched per kernel.
Dependencies/integration: attaches to VFS create/open/unlink hooks and optional `security_inode_create`; user space prints age in seconds from `delta` ms.
Risks/study notes: keyed by `dentry*`, so dentry reuse or missed creation can skew ages; only successful unlinks emit and clear `birth`; creation timestamp may be overwritten by multiple creation-path hooks.
