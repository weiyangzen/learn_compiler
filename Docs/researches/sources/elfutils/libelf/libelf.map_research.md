# Research: sources/elfutils/libelf/libelf.map

Source group: `group-004717-d43b9eec0bb4`
Grouped report: `Docs/researches/groups/group-004717-d43b9eec0bb4_research.md`

## `sources/elfutils/libelf/libelf.map`
Symbol version script for the libelf shared library. It assigns exported APIs to version nodes `ELFUTILS_1.0` through `ELFUTILS_1.7`, progressively adding newer functions like `gelf_getlib`, `gelf_getauxv`, `gelf_getnote`, `elf_getphdrnum`, and compression APIs, while hiding everything else via `local: *;`. This is ABI-relevant build metadata; study it to understand when a function became part of the stable shared-library surface.
