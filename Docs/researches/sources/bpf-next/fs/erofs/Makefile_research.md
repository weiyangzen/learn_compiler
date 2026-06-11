# Research: sources/bpf-next/fs/erofs/Makefile

Source group: `group-003563-2625d678d197`
Grouped report: `Docs/researches/groups/group-003563-2625d678d197_research.md`

## `sources/bpf-next/fs/erofs/Makefile`
- Purpose: object composition for EROFS and feature-gated subcomponents.
- Important symbols/configuration: always builds `super/inode/data/namei/dir/sysfs`; conditionally adds `xattr`, decompressor backends, `fileio`, `fscache`, and `ishare`.
- Dependencies/integration: mirrors the Kconfig matrix exactly and is the quickest way to map compile-time features to translation units.
