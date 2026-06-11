# Research: sources/bpf-next/fs/ubifs/sb.c

Source group: `group-003678-3fa425341aa4`
Grouped report: `Docs/researches/groups/group-003678-3fa425341aa4_research.md`

## `sources/bpf-next/fs/ubifs/sb.c`
- Purpose: owns UBIFS superblock lifecycle: create a default on-flash layout for empty volumes, read/validate/authenticate the superblock, optionally fix up free space, and enable the encryption feature flag.
- Key symbols/config: `DEFAULT_*` geometry constants, `get_default_compressor()`, `create_default_filesystem()`, `validate_sb()`, `authenticate_sb_node()`, `ubifs_read_superblock()`, `ubifs_fixup_free_space()`, `ubifs_enable_encryption()`.
- Dependencies/integration: drives early mount state in `struct ubifs_info`; calls LPT creation (`ubifs_create_dflt_lpt()`), raw node I/O (`ubifs_write_node*`, `ubifs_read_node()`), authentication/HMAC helpers, UUID generation, and later feeds geometry fields consumed by master/LPT/journal setup.
- Risks: geometry math is delicate and mixes percentages, caps, alignment, and minimums; format/feature gating is strict (`fmt_version`, `ro_compat_version`, auth/encryption/double-hash flags); auto-resize mutates `sup->leb_cnt` in memory and sets `superblock_need_write`; free-space fixup rewrites or unmaps every LEB with free tail space and is only safe on first RW mount.
- Study notes: default FS creation writes superblock, root inode, root index, dual master copies, and a fake commit-start node so the image looks like a normally committed filesystem; `validate_sb()` mostly validates fields already copied into `c`, not raw `sup`.
