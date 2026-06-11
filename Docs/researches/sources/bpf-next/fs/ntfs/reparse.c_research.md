# Research: sources/bpf-next/fs/ntfs/reparse.c

Source group: `group-003633-96b92c855deb`
Grouped report: `Docs/researches/groups/group-003633-96b92c855deb_research.md`

## `sources/bpf-next/fs/ntfs/reparse.c`
Purpose: NTFS reparse-point handling, including validation, index maintenance for `$Extend/$Reparse`, and WSL symlink/special-file support.

Important symbols:
- Validation helpers: `ntfs_is_valid_reparse_buffer()`, `valid_reparse_data()`, `ntfs_reparse_tag_mode()`.
- Read-side helpers: `ntfs_make_symlink()`, `ntfs_reparse_tag_dt_types()`.
- Index helpers: `open_reparse_index()`, `set_reparse_index()`, `remove_reparse_index()`, `update_reparse_data()`, `ntfs_delete_reparse_index()`.
- Write helpers: `ntfs_set_ntfs_reparse_data()`, `ntfs_reparse_set_wsl_symlink()`, `ntfs_reparse_set_wsl_not_symlink()`.

Dependencies:
- Uses attribute I/O, index APIs, directory lookup of `$Extend/$Reparse`, MFT dirtiness helpers, and NTFS reparse-point layout definitions.

Integration role:
- Supports creation and deletion of WSL-compatible symlinks, sockets, FIFOs, char/block devices from `namei.c`.
- Maintains the `$Reparse` index so filesystem metadata stays discoverable by tag+file reference.

Risks:
- `ntfs_reparse_tag_dt_types()` returns `PTR_ERR(vi)` even though its return type is `unsigned int`; negative errno values can wrap into large unsigned values.
- `ntfs_set_ntfs_reparse_data()` marks `xrni` dirty after `out:` even if `xrni` was never initialized because `open_reparse_index()` failed; visible control flow suggests this needs scrutiny.
- Validation is intentionally narrow for supported WSL tags; other reparse tags may be rejected even if structurally valid.

Study notes:
- Reparse support here is Linux/WSL-oriented, not generic Windows reparse processing.
- Data attribute and index entry updates are coupled; failures can leave the attribute removed or unindexed, with explicit corruption warnings.
