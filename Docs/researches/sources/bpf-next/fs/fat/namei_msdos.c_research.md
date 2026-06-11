# Research: sources/bpf-next/fs/fat/namei_msdos.c

Source group: `group-003583-a578be380ba5`
Grouped report: `Docs/researches/groups/group-003583-a578be380ba5_research.md`

## `sources/bpf-next/fs/fat/namei_msdos.c`
- Purpose: MSDOS-flavor pathname handling and inode operations for short-name-only semantics.
- Important symbols: `msdos_format_name()` validates and converts user names into 8.3 uppercase padded form; `msdos_find()` resolves names via `fat_scan()` and `ATTR_HIDDEN` rules; `msdos_lookup/create/mkdir/unlink/rmdir/rename()` implement directory operations; `msdos_dentry_operations` hashes/compares by formatted 8.3 name.
- Dependencies: reuses generic FAT directory helpers from `dir.c`, inode builders from `inode.c`, timestamp/update helpers, and mount options like `name_check`, `dotsOK`, and `nocase`.
- Integration role: this is the msdos-specific policy layer plugged into `fat_fill_super()` through `setup()`. It supplies `dir_ops`, dentry hashing, and filesystem-type registration for `"msdos"`.
- Risks: rename is complex and has manual rollback/corruption paths when moving directories across parents because `..` and inode position hashes both must be updated; user-visible dotfile behavior is mount-option dependent rather than native FAT metadata.
- Study notes: `msdos_format_name()` is the core ruleset for classic FAT names. Compare it with VFAT shortname generation in `namei_vfat.c` to see where semantics diverge.
