# Research: sources/gcc/libcpp/pch.cc

## Purpose
`pch.cc` owns libcpp’s precompiled-header state persistence around macro definitions, identifier state, dependency state, file-entry bookkeeping, and pushed pragma macros. It provides both validation logic for deciding whether a PCH can be reused and restoration logic that rehydrates the preprocessor state when reuse is allowed.

## Important APIs/data structures
- `struct macrodef_struct`: on-disk header for each serialized macro definition, containing `definition_length`, `name_length`, and `flags`.
- `struct cpp_savedstate`: temporary state used while serializing the “must be undefined” identifier set; contains `definedhash`, `hashsize`, `n_defs`, `defs`, and `definedstrs`.
- Hash helpers for identifier snapshots: `hashmem`, `cpp_string_hash`, `cpp_string_eq`, `cpp_string_free`.
- Serialization callbacks: `write_macdef`, `save_idents`, `count_defs`, `write_defs`, `collect_ht_nodes`, `save_macros`.
- Public write-side APIs: `cpp_save_state`, `cpp_write_pch_deps`, `cpp_write_pch_state`, `cpp_prepare_state`.
- Public read/validate APIs: `cpp_valid_state`, `cpp_read_state`.
- Pushed macro persistence: `_cpp_save_pushed_macros` and `_cpp_restore_pushed_macros`.
- Temporary macro preservation across PCH load: `saved_macro` and `save_macro_data`.

## Control flow
The write path is split in two phases. `cpp_save_state` snapshots currently defined identifiers into a hash table and writes current macro definitions via `write_macdef`. Later, `cpp_write_pch_deps` computes the identifiers that were previously undefined but have since appeared, sorts them, writes that null-separated string table, then appends the next `__COUNTER__` value. `cpp_write_pch_state` separately writes dependency state (`deps_save`), file entries, another `__COUNTER__` checkpoint for full-state restore, and pushed pragma macros.

The validation path in `cpp_valid_state` streams the serialized macro definitions from a file descriptor and checks each current macro for exact compatibility: poisoned state, existence, and full textual definition must match. It then loads the serialized “must remain undefined” table, sorts the current hash table entries, and rejects reuse if any previously-undefined identifier is now defined. Finally it checks `__COUNTER__`, allowing reuse only when the PCH did not consume it or the current TU has not consumed it either.

The restore path starts with `cpp_prepare_state`, which snapshots current user macros into malloc-managed strings and sorts them chronologically by source location. `cpp_read_state` then rebuilds `spec_nodes`, suppresses normal expansion while replaying saved macro definitions into the current reader, restores pragma-name state, replays dependency/file-entry state, restores `__COUNTER__` if still unused, and finally restores pushed macros.

## Dependencies
- Internal headers: `config.h`, `system.h`, `cpplib.h`, `internal.h`, `hashtab.h`, `mkdeps.h`.
- Uses libcpp hash traversal (`cpp_forall_identifiers`), macro text rendering (`cpp_macro_definition`), diagnostics (`cpp_errno`, `cpp_warning_syshdr`), line-map APIs, file-entry serialization hooks, and dependency persistence from `mkdeps.cc`.
- Uses low-level file APIs both through `FILE *` (`fread`/`fwrite`) and raw file descriptors (`read`, `lseek`) depending on the phase.

## Integration points
- Central integration point for GCC’s PCH workflow: callers decide validity with `cpp_valid_state`, preserve local macros with `cpp_prepare_state`, and restore the accepted PCH with `cpp_read_state`.
- Reads and writes dependency state through `deps_save`/`deps_restore`, so PCH reuse affects downstream dependency emission.
- Coordinates with line-map state to assign plausible source locations to restored macro definitions, including command-line and builtin cases.
- Restores pushed pragma macros into `r->pushed_macros`, integrating with pragma-macro handling outside this file.

## Risks
- The on-disk format is handwritten and versionless in this file; structural changes require careful coordinated updates or older PCH files become unreadable in opaque ways.
- Validation is intentionally strict on textual macro equality, so harmless formatting or toolchain-environment differences can disable PCH reuse.
- `cpp_write_pch_deps` and `cpp_write_pch_state` each serialize a `__COUNTER__` value for different restore/validation purposes; this split is subtle and easy to break when modifying format order.
- Restore logic recreates macro definitions from flattened strings, so token location fidelity is intentionally lossy; diagnostics or `-Wunused-macros` behavior depend on special-case location handling.
- Error handling mixes `FILE *` and fd-based reads and relies on callers preserving exact stream positions between phases.

## Test/build signals
- Success is observed when a PCH validates, restores macro/file/dependency state, and preserves diagnostics semantics closely enough for later compilation stages.
- Failure paths produce `CPP_W_INVALID_PCH` warnings for mismatches when enabled and `CPP_DL_ERROR` diagnostics on I/O or format failures.
- Key regression signals include poisoned macro mismatches, unexpected newly-defined identifiers, `__COUNTER__` conflicts, lost pragma macros, and incorrect dependency replay after PCH load.
