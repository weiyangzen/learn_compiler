# Research: sources/bpf-next/fs/nilfs2/Kconfig

Source group: `group-003622-50e999d86499`
Grouped report: `Docs/researches/groups/group-003622-50e999d86499_research.md`

## `sources/bpf-next/fs/nilfs2/Kconfig`
Purpose: build-time configuration entry for NILFS2 support. It declares the feature, dependencies selected automatically, and user-facing help text.

Important symbols/configuration: `config NILFS2_FS` is `tristate`, selects `BUFFER_HEAD`, `CRC32`, and `LEGACY_DIRECT_IO`. The help text describes NILFS2 as a log-structured filesystem with continuous checkpoints/snapshots and explicitly notes some unsupported features like atime, xattrs, and POSIX ACLs.

Dependencies/integration: this governs whether the `fs/nilfs2` objects in the Makefile are built into the kernel or as module `nilfs2`. The selected symbols hint at implementation style: buffer-head-heavy metadata handling and CRC use.

Risks: the help text’s unsupported-feature note is a compatibility warning for anyone comparing NILFS2 behavior to more feature-complete filesystems. `LEGACY_DIRECT_IO` selection suggests older I/O plumbing assumptions that may matter when auditing modern I/O interactions.

Study notes: use this as the high-level architectural statement before reading NILFS2 sources. It frames the filesystem as snapshot/checkpoint oriented, which explains metadata-heavy allocators and bmap logic.
