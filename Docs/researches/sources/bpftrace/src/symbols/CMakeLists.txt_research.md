# Research: sources/bpftrace/src/symbols/CMakeLists.txt

Source group: `group-004697-d56c186fcc51`
Grouped report: `Docs/researches/groups/group-004697-d56c186fcc51_research.md`

## `sources/bpftrace/src/symbols/CMakeLists.txt`
Purpose: build rule for the `symbols` static library. Important symbols/configuration: sources `elf_parser.cpp`, `kernel.cpp`, `user.cpp`; public compile definition `KERNEL_HEADERS_DIR="${KERNEL_HEADERS_DIR}"`; link dependencies `util`, `btf`, `${LIBELF_LIBRARIES}`, `${ZLIB_LIBRARIES}`. Dependencies: CMake cache variables and external libelf/zlib. Integration role: packages symbol-resolution functionality and injects the configured kernel-headers path into compilation. Risks/study notes: `KERNEL_HEADERS_DIR` materially changes runtime header-discovery behavior in `kernel.cpp`.
