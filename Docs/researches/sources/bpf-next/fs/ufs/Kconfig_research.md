# Research: sources/bpf-next/fs/ufs/Kconfig

Source group: `group-003680-d3a5df2c4ef6`
Grouped report: `Docs/researches/groups/group-003680-d3a5df2c4ef6_research.md`

## `sources/bpf-next/fs/ufs/Kconfig`
- **Purpose:** Kernel configuration surface for the UFS filesystem.
- **Key symbols/config:** `CONFIG_UFS_FS` enables read-only UFS support and selects `BUFFER_HEAD`; `CONFIG_UFS_FS_WRITE` gates experimental write support; `CONFIG_UFS_DEBUG` enables verbose debugging.
- **Dependencies / integration:** Drives whether `fs/ufs/Makefile` builds the module and whether `DEBUG`-guarded logging is compiled in.
- **Risks / study notes:** Help text makes write support explicitly dangerous/experimental. This is the top-level feature gate for the UFS half of the manifest.
