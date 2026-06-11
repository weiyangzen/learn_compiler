# Research: sources/elfutils/libdwfl/bzip2.c

Source group: `group-004712-4dcf498ca214`
Grouped report: `Docs/researches/groups/group-004712-4dcf498ca214_research.md`

## `sources/elfutils/libdwfl/bzip2.c`
Tiny build-time shim: defining `BZLIB` and including `gzip.c` reuses the gzip implementation for bzip2 with preprocessor-driven behavior. Dependency and integration are entirely textual/include based, so ABI behavior is inherited from `gzip.c`. Main study note is that changes in `gzip.c` implicitly affect bzip2 support too.
