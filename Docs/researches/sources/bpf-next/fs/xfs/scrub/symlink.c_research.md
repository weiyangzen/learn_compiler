# Research: sources/bpf-next/fs/xfs/scrub/symlink.c

Source group: `group-003698-f1dec44936f8`
Grouped report: `Docs/researches/groups/group-003698-f1dec44936f8_research.md`

## `sources/bpf-next/fs/xfs/scrub/symlink.c`
- Purpose: scrub symbolic link contents, including inline and remote-form symlinks.
- Important symbols: `xchk_setup_symlink` allocates `XFS_SYMLINK_MAXLEN + 1` bytes and asks repair code for reservation if needed; `xchk_symlink` validates inode type, zapped health, size bounds, local-format length, and remote target readability/content length.
- Dependencies: symlink helpers (`xfs_symlink_remote_read`), inode fork accessors, scrub health/error helpers, repair setup hook `xrep_setup_symlink`.
- Integration role: the scrub half of `XFS_SCRUB_TYPE_SYMLINK`; its output flags drive whether `symlink_repair.c` runs.
- Risks: inline symlinks are only checked structurally; remote symlinks depend on `strnlen`, so embedded NULs before `i_disk_size` are treated as corruption; only remote clean symlinks clear the `SYMLINK_ZAPPED` sickness here.
- Study notes: the extra byte in `sc->buf` is strictly for forced NUL termination during validation/repair flows.
