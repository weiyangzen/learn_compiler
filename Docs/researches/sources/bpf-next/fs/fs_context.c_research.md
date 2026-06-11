# Research: sources/bpf-next/fs/fs_context.c

Source group: `group-003584-7ac698091ee9`
Grouped report: `Docs/researches/groups/group-003584-7ac698091ee9_research.md`

## `sources/bpf-next/fs/fs_context.c`
- Purpose: generic filesystem context allocation, parameter parsing, duplication, logging, cleanup, and transition-to-reconfigure support for the modern mount API.
- Important symbols: `vfs_parse_fs_param()`, `vfs_parse_fs_param_source()`, `generic_parse_monolithic()`, `alloc_fs_context()`, `fs_context_for_mount()/submount()/reconfigure()`, `vfs_dup_fs_context()`, `logfc()`, `put_fs_context()`, `vfs_clean_context()`, `finish_clean_context()`.
- Dependencies/integration: interfaces with filesystem `init_fs_context`/`parse_param`/`dup`/`free` ops, LSM parsing and security state, namespace inheritance, `get_filesystem()`, and mount reconfiguration paths.
- Risks: ownership transfer of `source`, `security`, and `root` is explicit and easy to misuse in filesystem code; parse ordering matters because generic sb flags and LSMs can consume parameters before filesystem-specific parsing.
- Study notes: unknown parameters fall through in a controlled order: common VFS flags -> LSM -> filesystem parser -> default `source` handling -> `invalf()`.
