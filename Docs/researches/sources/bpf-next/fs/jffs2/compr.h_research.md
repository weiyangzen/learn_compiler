# Research: sources/bpf-next/fs/jffs2/compr.h

Source group: `group-003597-4674ec960ab9`
Grouped report: `Docs/researches/groups/group-003597-4674ec960ab9_research.md`

## `sources/bpf-next/fs/jffs2/compr.h`
- Purpose: compression subsystem interface and constants.
- Important symbols/config: compressor priorities (`JFFS2_*_PRIORITY`), compression modes (`JFFS2_COMPR_MODE_*`), `FAVOUR_LZO_PERCENT`, and `struct jffs2_compressor` fields for callbacks, disable flag, scratch buffer, and stats.
- Dependencies: core JFFS2 types (`jffs2_fs_i.h`, `jffs2_fs_sb.h`, `nodelist.h`), kernel memory/list/type headers, and Kconfig gates like `CONFIG_JFFS2_ZLIB`, `CONFIG_JFFS2_LZO`.
- Integration role: defines the ABI between the manager in `compr.c` and individual codec backends.
- Risks: `struct jffs2_compressor` stores mutable runtime state directly in the backend descriptor, so lifetime and synchronization matter; disabled macros for Rubin codecs are compile-time policy knobs, not runtime options.
- Study notes: absent backends compile to inline no-op init/exit stubs, so `jffs2_compressors_init()` can call them unconditionally.
