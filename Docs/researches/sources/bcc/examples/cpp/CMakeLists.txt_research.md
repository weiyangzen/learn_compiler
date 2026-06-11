# Research: sources/bcc/examples/cpp/CMakeLists.txt

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/bcc/examples/cpp/CMakeLists.txt`
- Purpose: build recipe for all C++ examples.
- Important symbols/deps: sets include paths for generated headers, BCC API, LLVM, and either vendored or packaged libbpf headers; builds every `*.cc`; links `bcc-static` or `bcc-shared`; optional install via `INSTALL_CPP_EXAMPLES`.
- Integration/risk/study: this is the integration hub for example binaries; `file(GLOB EXAMPLES *.cc)` is convenient but can hide accidental source pickup.
