# Research: sources/bpftrace/src/output/CMakeLists.txt

Source group: `group-004693-7f4c58ec77f1`
Grouped report: `Docs/researches/groups/group-004693-7f4c58ec77f1_research.md`

## `sources/bpftrace/src/output/CMakeLists.txt`
- Purpose: builds the `output` static library from `json.cpp`, `output.cpp`, and `text.cpp`.
- Important configuration: `target_link_libraries(output util)` makes output formatting depend on shared utility code.
- Dependencies: CMake build system and the `util` target.
- Integration role: isolates output backends into a dedicated library that other bpftrace components can link.
- Risks: header-only helpers like `capture.h`/`discard.h` are not explicit sources, so changes there rely on dependents recompiling correctly.
- Study notes: only concrete emitter implementations are compiled here; interfaces/wrappers live in headers.
