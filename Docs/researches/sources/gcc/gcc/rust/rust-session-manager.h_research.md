# Research: sources/gcc/gcc/rust/rust-session-manager.h

## Purpose
Declares the Rust frontend's session-level state and configuration structures: `TargetOptions`, `CompileOptions`, and the singleton `Session` that owns frontend orchestration for one compiler invocation.

## Important APIs/data structures
- `struct TargetOptions`
  - `features`: `unordered_map<string, unordered_set<optional<string>>>`
  - `enum class CrateType`
  - accessors/mutators: `set_crate_type`, `get_crate_type`, `has_key`, `has_key_value_pair`, `get_singular_value`, `get_values_for_key`, `insert_key`, `insert_key_value_pair`
  - helpers: `dump_target_options`, `init_derived_values`, `enable_implicit_feature_reqs`
- `struct CompileOptions`
  - `enum DumpOption`
  - dump option set and excluded-node set
  - target data, crate name, edition, compile step, panic strategy, metadata output path
  - `CliAttributeContent`
  - control helpers like `dump_option_enabled`, `enable_dump_option`, `enable_all_dump_options`, `add_excluded`, `set_crate_name`, `set_edition`, `set_crate_type`, `is_proc_macro`, `set_compile_step`, `set_panic_strategy`, `set_metadata_output`
  - enums `Edition`, `CompileStep`, and `PanicStrategy`
- `struct Session`
  - public state references: `options`, `injected_crate_name`, `extern_crates`, `extra_files`, `linemap`, `mappings`
  - singleton API: `get_instance`
  - lifecycle and pipeline entry points: `init`, `handle_option`, `handle_input_files`, `init_options`, `handle_crate_name`, `load_extern_crate`
  - helper `include_extra_file`
  - private pipeline helpers: `compile_crate`, dump helpers, `register_plugins`, `injection`, `expansion`, `handle_cfg_option`, `handle_extern_option`

## Control flow
The header lays out a layered control model:
- `TargetOptions` accumulates cfg-relevant target/environment facts and derives implicit keys/features.
- `CompileOptions` adds frontend execution controls such as dump choices, edition, crate type, stop-after stage, and panic strategy.
- `Session` owns one invocation's live state and drives the actual compilation pipeline.

The enum `CompileStep` reveals the intended coarse pipeline checkpoints from AST parsing through final compilation. The header also makes the singleton pattern explicit by deleting copy/assignment and hiding the constructor.

## Dependencies
- Includes `rust-linemap.h`, `rust-backend.h`, `rust-hir-map.h`, `rust-name-resolution-context.h`, `config.h`, `rust-system.h`, `coretypes.h`, `options.h`, and `optional.h`.
- Forward-declares parser, lexer, AST crate, and HIR crate types to reduce include weight.

## Integration points
- Consumed by `rust-lang.cc`, which delegates option and parse hooks to `Session`.
- Implemented in `rust-session-manager.cc`.
- Shares `Analysis::Mappings` and `Linemap` state with the rest of the frontend.
- Option enums and helpers are used by command-line handling defined in GCC option tables.

## Risks
- `TargetOptions::features` is a very flexible but loosely constrained structure, so callers must impose semantic discipline themselves.
- Session stores substantial mutable global-ish state because it is a singleton; accidental reuse across logically separate compilations would be problematic.
- `include_extra_file` returns a `const char*` into `extra_files`, so callers rely on vector element stability after future pushes.

## Test/build signals
- Declares the selftest hook `selftest::rust_crate_name_validation_test`.
- The explicit enums and helper methods give integration tests stable points to probe option handling and compile-stop behavior.
