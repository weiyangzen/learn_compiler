# Research: sources/bcc/cmake/clang_libs.cmake

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/bcc/cmake/clang_libs.cmake`
- Purpose: derive the LLVM/clang library link set based on build mode and detected LLVM version/features.
- Important symbols/deps: builds `llvm_libs`, `clang_libs`, `clang_lib_exclude_flags`, and `llvm_lib_exclude_flags`; uses `llvm_map_components_to_libnames` and appends version-specific components like `windowsdriver`, `frontendhlsl`, `frontenddriver`, `libclangAPINotes`.
- Integration/risk/study: ABI/link correctness depends heavily on this file; order-sensitive static linking and LLVM-version branching are the main areas to audit when link failures appear.
