# Research: sources/bpf-next/kernel/gcov/clang.c

Source group: `group-003915-721e09cc581e`
Grouped report: `Docs/researches/groups/group-003915-721e09cc581e_research.md`

## `sources/bpf-next/kernel/gcov/clang.c`
Clang/LLVM-specific gcov adapter: `llvm_gcov_init()` allocates a per-module `gcov_info`, temporarily stores it in global `current_info`, invokes LLVM’s writeout callback chain (`llvm_gcda_*`), then links the result into `clang_gcov_list` and emits `GCOV_ADD` under `gcov_lock`. Important symbols are the local `struct gcov_info` / `gcov_fn_info`, list-based iteration (`gcov_info_next()`), compatibility/add/reset/dup/free helpers, and `convert_to_gcda()` which serializes LLVM counters into gcda records. Dependencies are kernel list/memory APIs plus generic `gcov.h`; key risk is reliance on implicit callback ordering and global `current_info`, so malformed or concurrent writeout paths would corrupt state, and `gcov_info_add()` assumes compatible function ordering/counts without extra bounds checks.
