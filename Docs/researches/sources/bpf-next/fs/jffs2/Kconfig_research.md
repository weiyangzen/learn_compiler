# Research: sources/bpf-next/fs/jffs2/Kconfig

Source group: `group-003596-1fef3579c212`
Grouped report: `Docs/researches/groups/group-003596-1fef3579c212_research.md`

## `sources/bpf-next/fs/jffs2/Kconfig`
- Purpose: Kconfig surface for enabling JFFS2 and selecting optional behaviors that alter compiled code and on-flash compatibility.
- Important symbols/configuration: `JFFS2_FS` is the root tristate and depends on `MTD`; optional features include `JFFS2_FS_WRITEBUFFER`, `JFFS2_SUMMARY`, `JFFS2_FS_XATTR`, `JFFS2_FS_POSIX_ACL`, `JFFS2_FS_SECURITY`, and compressor toggles (`ZLIB`, `LZO`, `RTIME`, `RUBIN`); `JFFS2_COMPRESSION_OPTIONS` exposes the default compression-mode choice.
- Dependencies: selects compression and ACL/security support symbols, and gates source inclusion in the Makefile with `CONFIG_*`.
- Integration role: drives binary composition and feature codepaths across JFFS2 sources, including ACL support and summary/write-buffer logic.
- Risks: several options affect media compatibility, especially compressor choice and fast-mount summary usage; `JFFS2_FS_POSIX_ACL` and security labels are unavailable unless `XATTR` is enabled.
- Study notes: treat the help text as part of the ABI story, because it explicitly warns when images may become unreadable by older kernels/bootloaders.
