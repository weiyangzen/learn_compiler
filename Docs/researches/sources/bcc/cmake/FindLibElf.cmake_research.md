# Research: sources/bcc/cmake/FindLibElf.cmake

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/bcc/cmake/FindLibElf.cmake`
- Purpose: detect `libelf` and probe API details needed by BCC.
- Important symbols/deps: finds include/lib locations, sets `LIBELF_FOUND`, and compile-checks `elf_getshdrstrndx` into `ELF_GETSHDRSTRNDX`.
- Integration/risk/study: the extra symbol probe handles API variation across libelf versions, which matters for source compatibility and downstream conditional compilation.
