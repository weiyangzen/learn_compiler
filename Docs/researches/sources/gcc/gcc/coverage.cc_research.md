# Research: sources/gcc/gcc/coverage.cc

## Purpose

`coverage.cc` implements GCC's compile-time side of gcov/coverage and profile data handling. It reads existing `.gcda` data when profile-guided compilation needs it, emits `.gcno` notes when test coverage is enabled, tracks per-function counter variables, and synthesizes the static `__gcov_*` metadata objects that libgcov consumes at runtime.

## Important APIs and Data Structures

- Lifecycle entry points from `coverage.h`:
  - `coverage_init`
  - `coverage_init_file`
  - `coverage_begin_function`
  - `coverage_end_function`
  - `coverage_finish_file`
  - `coverage_finish`
  - `coverage_remove_note_file`
- Checksum/profile helpers:
  - `coverage_compute_lineno_checksum`
  - `coverage_compute_cfg_checksum`
  - `coverage_compute_profile_id`
- Counter allocation/access helpers:
  - `coverage_counter_alloc`
  - `tree_coverage_counter_ref`
  - `tree_coverage_counter_addr`
  - `get_coverage_counts`
  - `get_gcov_type`
- Persistent structures:
  - `coverage_data`: GTY-tracked linked-list node for each emitted function, holding ident/checksums, function decl, and per-counter vars.
  - `counts_entry`: hash-table record for counts loaded from `.gcda`, keyed by function ident and counter kind.
- Global state:
  - per-program masks like `prg_ctr_mask`
  - per-function arrays `fn_v_ctrs`, `fn_n_ctrs`, `fn_b_ctrs`
  - output file names `bbg_file_name` and `da_file_name`
  - synthesized metadata decls `gcov_info_var`, `gcov_fn_info_type`, and `gcov_fn_info_ptr_type`

## Control Flow

`coverage_init` is the early file-level entry point. It computes the `.gcda` path, sets up dump infrastructure, optionally mangles paths under profile prefixes, seeds `bbg_file_stamp`, and reads existing count data through `read_counts_file` when branch probabilities are being consumed. If note generation is enabled, it also derives the `.gcno` output name.

`read_counts_file` opens the data file, validates magic/version, folds the incoming stamp into `bbg_file_stamp`, then walks gcov tags. Function records establish the current function ident and checksums; counter tags populate or validate `counts_entry` rows in `counts_hash`; object summaries seed profile summary globals. Corruption, checksum mismatches, and I/O errors tear down the hash and emit diagnostics.

During function compilation, `coverage_counter_alloc` creates or extends per-function counter arrays, while `tree_coverage_counter_ref` and `_addr` build tree references to the latest allocation range. `coverage_begin_function` writes `.gcno` function headers when note emission is active. `coverage_end_function` freezes the current function's counter vars into a `coverage_data` node, finalizes array decl sizes, appends the node to the global list, and merges the function mask into the program mask.

At finalization, `coverage_finish` calls `coverage_obj_init`, walks the retained function list, builds one `__gcov_fn_info` object per function, accumulates an object checksum, then emits the final `__gcov_info` object and supporting arrays. Helper builders such as `build_fn_info_type`, `build_info_type`, `build_fn_info`, `build_info`, `build_init_ctor`, `build_gcov_exit_decl`, and `build_gcov_info_var_registration` synthesize the static metadata and registration hooks consumed by libgcov.

## Dependencies

- Depends on GCC tree, cgraph, varpool, pass-manager, and output infrastructure headers.
- Includes `gcov-io.cc` directly, so the file embeds the gcov reader/writer implementation rather than calling a separate library wrapper.
- Uses libgcov conventions and definitions from `gcov-io.h` and `gcov-counter.def`.
- Consults compiler-global flags such as `flag_test_coverage`, `flag_branch_probabilities`, `flag_auto_profile`, `flag_compare_debug`, and prefix-mapping/profile options.
- Relies on external initialization of callgraph profile IDs; several paths assert `coverage_node_map_initialized_p()` before using `cgraph_node::profile_id`.

## Integration Points

- This file is the bridge between GCC's internal CFG/tree world and libgcov's runtime metadata ABI.
- The counter-reference builders are consumed by instrumentation passes that need trees pointing at coverage arrays.
- `get_coverage_counts` feeds profile consumers during PGO, with warnings and dump output when profile data is missing or mismatched.
- The emitted constructors/destructors or dedicated section registration connect compiled objects to runtime registration functions like `__gcov_init` and `__gcov_exit`.
- Path mangling and prefix-remapping integrate coverage output with reproducible builds, profile directory relocation, and debug prefix mapping.

## Risks

- The file maintains substantial mutable global state; ordering mistakes between init, per-function emission, and finish would corrupt output silently.
- `coverage_compute_cfg_checksum` is intentionally shape-based rather than semantics-based, so some source changes can keep the same checksum and allow stale profiles to be reused incorrectly.
- Mismatch handling is intentionally tolerant in some cases, returning `NULL` counts and letting compilation continue. That preserves builds but can degrade optimization quality.
- Direct inclusion of `gcov-io.cc` increases build coupling and makes interface changes in gcov I/O immediately impact this translation unit.
- The file-name and prefix logic is platform-sensitive and easy to get wrong for relative paths, remapping, or alternate object layouts.

## Test/Build Signals

- The file emits many targeted warnings and errors for missing profiles, checksum mismatches, invalid line ranges, bad gcov magic/version, and output failures; those are strong integration-test hooks.
- Successful builds under `-ftest-coverage`, `-fprofile-arcs`, `-fprofile-use`, and related profile-prefix modes are important because this file branches heavily on option combinations.
- `checking` or dump-enabled builds provide additional signals through asserts on profile-id initialization and optimization-dump notes about missing or ignored profile data.
