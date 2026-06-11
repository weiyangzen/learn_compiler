# Research: sources/bpf-next/drivers/mtd/mtdsuper.c

Source group: `group-002334-8e40d211732b`
Grouped report: `Docs/researches/groups/group-002334-8e40d211732b_research.md`

## `sources/bpf-next/drivers/mtd/mtdsuper.c`
- Purpose: shared helper for mounting MTD-backed filesystems by turning an `mtd_info` into a VFS superblock.
- Important symbols/config: `get_tree_mtd()` parses mount sources in `mtd:<name>`, `mtd<number>`, or legacy `/dev/mtdblockN` form. `mtd_get_sb()` allocates/reuses the superblock with `sget_dev()`, sets `sb->s_mtd`/`sb->s_bdi`, and delegates filesystem-specific setup to `fill_super`. `kill_mtd_super()` pairs shutdown with `put_mtd_device()`.
- Dependencies/integration: depends on the VFS `fs_context` mount API, `mtdcore` device lookup helpers, and optionally block-device lookup under `CONFIG_BLOCK`. Exported helpers are intended for MTD-backed filesystem drivers.
- Risks: legacy block-device mounting remains supported only when `CONFIG_BLOCK` is enabled; otherwise callers must use the MTD-specific source syntax. Error reporting is mount-context based (`errorf`, `invalf`) and only covers visible parsing branches.
- Study notes: the file is intentionally thin glue; filesystem policy lives in per-filesystem `fill_super()` implementations, while MTD lifetime handling is centralized here.
