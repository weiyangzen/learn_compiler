# Research: sources/bpf-next/fs/overlayfs/Kconfig

Source group: `group-003650-18eef63cfba2`
Grouped report: `Docs/researches/groups/group-003650-18eef63cfba2_research.md`

## `sources/bpf-next/fs/overlayfs/Kconfig`
- Purpose: build-time feature switches for overlayfs.
- Important symbols/config: `OVERLAY_FS`, `OVERLAY_FS_REDIRECT_DIR`, `OVERLAY_FS_REDIRECT_ALWAYS_FOLLOW`, `OVERLAY_FS_INDEX`, `OVERLAY_FS_NFS_EXPORT`, `OVERLAY_FS_XINO_AUTO`, `OVERLAY_FS_METACOPY`, `OVERLAY_FS_DEBUG`.
- Dependencies/integration: feature options gate runtime behaviors implemented in the overlayfs sources here; `NFS_EXPORT` depends on `INDEX` and excludes `METACOPY`; `METACOPY` selects redirect support.
- Risks/study notes: many options explicitly warn about backward-incompatible on-disk semantics, especially redirects, index, NFS export, and metacopy; `XINO_AUTO` trades inode-number compatibility for a unified address space.
