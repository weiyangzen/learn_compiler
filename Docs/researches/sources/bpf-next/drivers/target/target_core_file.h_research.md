# Research: sources/bpf-next/drivers/target/target_core_file.h

Source group: `group-003357-65d2172a94d0`
Grouped report: `Docs/researches/groups/group-003357-65d2172a94d0_research.md`

## `sources/bpf-next/drivers/target/target_core_file.h`
- Purpose: FILEIO backend constants and private object layouts.
- Important symbols/configuration: `FD_VERSION`, size limits like `FD_MAX_DEV_NAME`, `FD_MAX_DEV_PROT_NAME`, `FD_BLOCKSIZE`, `FD_MAX_BYTES`, and flags `FBDF_HAS_PATH`, `FBDF_HAS_SIZE`, `FDBD_HAS_BUFFERED_IO_WCE`, `FDBD_HAS_ASYNC_IO`. `struct fd_dev` stores parsed config, live `struct file *` handles, derived sizing, and the embedded `struct se_device`. `struct fd_host` tracks per-HBA device numbering.
- Dependencies: includes `target_core_base.h`; object layouts are consumed directly by `target_core_file.c`.
- Integration role: backend-private ABI between generic target core and the FILEIO implementation.
- Risks: `FD_MAX_BYTES` is tied to iovec count assumptions in VFS I/O paths; `fd_dev_name` and protection-path sizing are fixed-length buffers, so truncation behavior matters in parameter parsing.
- Study notes: `fd_table_count` exists in `struct fd_dev` but is not used in the visible implementation, so it may be legacy or used elsewhere.
