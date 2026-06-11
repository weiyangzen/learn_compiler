# Research: sources/bcc/CMakeLists.txt

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/bcc/CMakeLists.txt`
- Purpose: top-level BCC build orchestration defining project options, dependency discovery, submodule bootstrap, compiler settings, and subdirectory layout.
- Important symbols/deps: options such as `ENABLE_LLVM_NATIVECODEGEN`, `ENABLE_CLANG_JIT`, `ENABLE_USDT`, `ENABLE_TESTS`, `ENABLE_LIBDEBUGINFOD`; invokes custom find modules, LLVM/clang discovery, git submodule updates, install prefix defaults, and `add_subdirectory(...)`.
- Integration/risk/study: this is the build system control plane; notable risks are side-effectful `git config --global safe.directory`, configure-time submodule updates, many version-gated LLVM/clang assumptions, and feature coupling around `ENABLE_CLANG_JIT`.
