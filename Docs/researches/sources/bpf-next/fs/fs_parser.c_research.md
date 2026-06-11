# Research: sources/bpf-next/fs/fs_parser.c

Source group: `group-003585-c4b01aee67b0`
Grouped report: `Docs/researches/groups/group-003585-c4b01aee67b0_research.md`

## `sources/bpf-next/fs/fs_parser.c`
- **Purpose:** Generic VFS-side parser for filesystem mount/reconfigure parameters. It matches `struct fs_parameter` keys against a `struct fs_parameter_spec` table, performs type conversion, and reports parse results via `struct fs_parse_result`.
- **Important symbols:** `lookup_constant` / `__lookup_constant` resolve named constants; `fs_lookup_key` handles key matching plus `no<flag>` negation; `__fs_parse` is the main dispatcher; `fs_lookup_param` resolves string/filename params to `struct path`; `fs_param_is_*` helpers implement common type validators/converters.
- **Dependencies/config:** Uses `fs_context`, `fs_parser`, `filename_lookup`, user namespace UID/GID helpers, and logging helpers from `internal.h` such as `warn_plog`, `inval_plog`, `errorf`. `CONFIG_VALIDATE_FS_PARSER` enables duplicate-name validation for parser tables.
- **Integration role:** Filesystems provide parameter description tables and converter callbacks; this file provides the shared parsing path used by `vfs_parse_fs_param`-style callers and by mount API syscalls.
- **Risks:** Flag-vs-valued parameter ambiguity is tolerated by returning an alternate match from `fs_lookup_key`; empty-string acceptance depends on `fs_param_can_be_empty`; `fs_param_is_blockdev` is a stub returning success, so real block-device enforcement must happen elsewhere.
- **Study notes:** Follow the lifecycle from syscall-built `struct fs_parameter` to `__fs_parse`, then into per-type helpers. Pay attention to how negated flags and deprecation warnings are surfaced.
