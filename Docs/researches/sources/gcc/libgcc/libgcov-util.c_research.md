# Research: sources/gcc/libgcc/libgcov-util.c

## Purpose
Implements host-side gcov utility logic for reading `.gcda` files into memory, merging and scaling profiles, normalizing counts, deserializing gcfn/gcda streams, and computing profile-overlap statistics for `gcov-tool`.

## Important APIs/data structures
- Profile readers: `gcov_read_profile_dir`, `read_gcda_file`, `deserialize_profiles`, `get_target_profiles_for_merge`.
- Merge/scaling APIs: `gcov_profile_merge`, `gcov_profile_merge_stream`, `gcov_profile_scale`, `gcov_profile_normalize`.
- Overlap analysis: `gcov_profile_overlap`, `calculate_overlap`, `compute_one_gcov`, `set_flag`.
- Parsing state: `curr_gcov_info`, `gcov_info_head`, `curr_fn_info`, `k_ctrs`, `k_ctrs_mask`, `ctr_merge_functions`.
- Utility state for offline merge weights: `gcov_value_buf`, `gcov_merge_weight`.

## Control flow
The file has three large roles. First, it parses gcda files by dispatching tags through `tag_table`, constructing `gcov_info` / `gcov_fn_info` objects with obstacks and heap buffers. Second, it performs offline transformations: profile merge matches modules by filename, scales destination/source weights, converts top-N disk layout back into in-memory linked lists, and applies merge functions through a fake in-memory counter stream. Third, it computes overlap metrics by matching modules/functions across two profiles, classifying files as zero/cold/hot, and aggregating per-function and per-object overlap scores.

## Dependencies
- Built with `IN_GCOV_TOOL`, so it uses host headers and GCC host support such as `diagnostic.h`, `intl.h`, `demangle.h`, `version.h`, `obstack.h`, and optionally `ftw.h`.
- Relies on merge helpers declared in `libgcov.h`.

## Integration points
- Linked into `gcov-tool`, not the target runtime.
- Reuses the same `gcov_info` shape and merge functions as the runtime driver.
- Reads both file trees and serialized stdin/file streams produced by freestanding gcov helpers.

## Risks
- Parser correctness depends on exact gcda tag/layout handling.
- Filename-based module matching can be ambiguous or expensive for very large profile sets.
- Top-N conversion and weighted merge logic must stay consistent with runtime serialization.

## Test/build signals
- Build signal is successful host compilation with `IN_GCOV_TOOL`.
- Runtime signals include correct profile directory ingestion, stable merge/scale output, and sensible overlap reports with mismatch diagnostics.
