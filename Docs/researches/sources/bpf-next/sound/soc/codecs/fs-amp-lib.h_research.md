# Research: sources/bpf-next/sound/soc/codecs/fs-amp-lib.h

Source group: `group-004287-b0d06e0e1245`
Grouped report: `Docs/researches/groups/group-004287-b0d06e0e1245_research.md`

## `sources/bpf-next/sound/soc/codecs/fs-amp-lib.h`
- Packed firmware ABI and shared helper definitions for FourSemi amp firmware. It defines command packages, table/index formats, scene/file/reg tables, firmware header/date layout, and runtime container structs.
- Important symbols are `FS_CMD_DELAY`, `FS_CMD_BURST`, `FS_CMD_UPDATE`, `enum fs_index_type`, `struct fs_amp_scene`, and `struct fs_amp_lib`. `FS_SOC_ENUM_EXT` is a small convenience macro for mixer control declarations.
- Integration role is twofold: on-disk firmware schema for `fs-amp-lib.c`, and in-memory scene model consumed by codec drivers.
- Risks/study notes: `#pragma pack` plus bitfield `struct fs_fwm_date` makes the binary layout compiler/ABI sensitive; `FS_CMD_BURST` is defined here but not implemented by `fs210x.c`.
