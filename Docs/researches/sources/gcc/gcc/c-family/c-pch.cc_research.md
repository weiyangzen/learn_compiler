# Research: sources/gcc/gcc/c-family/c-pch.cc

## Purpose

`c-pch.cc` implements precompiled-header support shared by the C-family front ends. It writes a GCC-specific PCH header, snapshots libcpp state, validates candidate PCH files against compiler/target/options state, restores the saved compiler state, and exposes the `#pragma GCC pch_preprocess` entry point used by preprocessed output.

## Important APIs and Data Structures

- `struct c_pch_validity`: serialized validity record containing debug format state, exact-match option bytes, and target-specific validity payload length.
- `pch_matching[]`: table of option variables that must match exactly between PCH creation and reuse; this file currently enforces `flag_exceptions`.
- `get_ident()`: generates the 8-byte PCH file magic, including language-specific variation.
- `pch_init()`, `pch_cpp_save_state()`, and `c_common_write_pch()`: write-side lifecycle for opening the file, emitting fixed metadata, and saving GCC/libcpp state.
- `c_common_valid_pch()`: validates magic, executable checksum, option bytes, target payload, and saved preprocessor macro state.
- `c_common_read_pch()`: restores GCC garbage-collected state and libcpp state from an already-open file descriptor.
- `lang_post_pch_load`: optional callback that lets the active front end react after a PCH restore.

## Control Flow

1. `pch_init` runs at compile start when `pch_file` is set. It opens the destination file, writes a provisional magic string, the compiler executable checksum, `c_pch_validity`, and target-specific validity bytes.
2. `pch_cpp_save_state` records libcpp state either immediately or lazily if the output file is not open yet; this is synchronized with implicit include processing from `c-opts.cc`.
3. `c_common_write_pch` finishes PCH generation by preparing target options, writing dependency and GCC garbage-collected state, writing libcpp state, saving diagnostics state, and then overwriting the provisional magic with the final language/version-specific identifier.
4. `c_common_valid_pch` is the reusable gate for PCH loading. It rejects modules mode, mismatched magic/version/language, mismatched executable checksum, incompatible debug info mode, mismatched option bytes, target hook rejection, or libcpp macro-state mismatches.
5. `c_common_read_pch` restores the saved state: it disables future `valid_pch` callbacks, preserves the current location/trace state, prepares libcpp for restore, runs `gt_pch_restore`, rebinds line maps, restores macro state, restores diagnostics state, and calls `lang_post_pch_load` if provided.
6. `c_common_pch_pragma` is the pragma-facing wrapper for preprocessed input. It insists on `-fpreprocessed`, opens the file, validates it, restores it, and aborts on failure.

## Dependencies

- Target hooks: `targetm.get_pch_validity`, `targetm.pch_valid_p`, `targetm.prepare_pch_save`.
- Libcpp PCH and macro-state APIs: `cpp_save_state`, `cpp_valid_state`, `cpp_prepare_state`, `cpp_read_state`, `cpp_write_pch_state`, `cpp_write_pch_deps`.
- GCC PCH runtime: `gt_pch_save`, `gt_pch_restore`, `prepare_target_option_nodes_for_pch`, `host_hooks.gt_pch_use_address`.
- Diagnostics and debug hooks: `global_dc->pch_save`, `global_dc->pch_restore`, `debug_hooks->handle_pch`.
- Time accounting via `timevar_push/pop`.

## Integration Points

- Tied to `c-opts.cc` through `flag_pch_preprocess`, `c_common_no_more_pch`, implicit-include sequencing, and preprocess callback registration.
- Cooperates with libcpp so PCH validity includes both macro state and dependency metadata, not just GCC IR state.
- Exposes an external hook (`lang_post_pch_load`) so language-specific front ends can repair additional state after restore.
- Integrates with debug formats and target option nodes so restored compilations remain compatible with the current toolchain configuration.

## Risks

- PCH reuse is intentionally conservative. Small differences in executable checksum, language, debug format, target payload, or macro state invalidate the file.
- `flag_modules` causes unconditional rejection, so any attempt to mix C++ modules and this PCH path fails by design.
- The file mixes raw file descriptors, `FILE *`, and GC-restored state. Any mismatch in ownership or read position would corrupt restoration.
- Line-map restoration is delicate: the code manually recreates entry/rename maps to keep source locations monotonic across restore.
- The exact-match option table is narrow and manual. Future front-end flags that affect PCH safety must be added explicitly.

## Test/Build Signals

- The file contains no local selftests; correctness is signaled through validation diagnostics and successful reuse.
- Warnings use `CPP_W_INVALID_PCH` to explain mismatches such as wrong compiler version, wrong language, different debug format, or changed option settings.
- Hard failures are escalated with `fatal_error` when file I/O or state restore cannot proceed.
- Timing buckets (`TV_PCH_SAVE`, `TV_PCH_RESTORE`, `TV_PCH_CPP_SAVE`, `TV_PCH_CPP_RESTORE`) are explicit profiling hooks for build-time behavior.
