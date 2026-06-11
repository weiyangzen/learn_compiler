# Research: sources/bpf-next/lib/zstd/Makefile

Source group: `group-003989-f459927230c7`
Grouped report: `Docs/researches/groups/group-003989-f459927230c7_research.md`

## `sources/bpf-next/lib/zstd/Makefile`
- Top-level build wiring for kernel zstd compression, decompression, and common support objects.
- Important configuration gates are `CONFIG_ZSTD_COMPRESS`, `CONFIG_ZSTD_DECOMPRESS`, and `CONFIG_ZSTD_COMMON`; study this file to see the library split and object composition before diving into individual modules.
