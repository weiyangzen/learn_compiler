# Research: sources/gcc/gcc/rust/rust-session-manager.cc

## Purpose
Implements the Rust frontend's singleton compiler session. It owns option handling, target/cfg accumulation, crate-name validation, dump-file control, extern-crate loading, and the end-to-end frontend pipeline from parsing through expansion, resolution, lowering, analysis, metadata emission, and backend handoff.

## Important APIs/data structures
- Singleton/session lifecycle:
  - `Session::get_instance`
  - `Session::init`
  - `Session::init_options`
- Option/input handlers:
  - `Session::handle_option`
  - `Session::handle_extern_option`
  - `Session::handle_cfg_option`
  - `Session::enable_dump`
  - `Session::handle_excluded_node`
  - `Session::handle_input_files`
- Crate naming and CLI attribute parsing:
  - `infer_crate_name`
  - `validate_crate_name`
  - `Session::handle_crate_name`
  - `parse_cli_attributes`
- Compilation pipeline:
  - `Session::compile_crate`
  - `Session::register_plugins`
  - `Session::injection`
  - `Session::expansion`
- Dump helpers:
  - `dump_ast_pretty`
  - `dump_ast_pretty_internal`
  - `dump_name_resolution`
  - `dump_hir`
  - `dump_hir_pretty`
- External crate loading:
  - `Session::load_extern_crate`
- Target option helpers:
  - `TargetOptions::dump_target_options`
  - `TargetOptions::init_derived_values`
  - `TargetOptions::enable_implicit_feature_reqs`
- Selftest:
  - `selftest::rust_crate_name_validation_test`

## Control flow
This file is the frontend pipeline controller.

Initialization flow:
1. `Session::init` calls target hooks `targetrustm.rust_cpu_info()` and `targetrustm.rust_os_info()`.
2. It seeds mandatory target keys like `target_pointer_width` and `target_endian`.
3. It constructs the singleton `Linemap`, initializes the backend via `Backend::init()`, and grabs `Analysis::Mappings`.

Option flow:
- `handle_option` receives GCC option codes and updates search paths, extern crates, crate name/type/edition/panic strategy, compile-stop point, metadata output path, dump options, and cfg entries.
- `enable_dump` maps textual dump names onto `CompileOptions::DumpOption` flags and optional internal-dump exclusions.

Compilation flow in `compile_crate`:
1. Rejects non-experimental use unless the flag or environment variable explicitly opts in.
2. Opens the source file and prepares optional lexer dumping.
3. Parses CLI-injected attributes.
4. Builds `Lexer` and `Parser`, validates UTF-8, and parses an `AST::Crate`.
5. Resolves the crate name and current crate number.
6. Emits optional target/AST dumps.
7. Stores the AST in `Analysis::Mappings`.
8. Runs staged passes, bailing out after each stage if `saw_errors()` or `compile_until` says to stop:
   - register plugins
   - injection
   - attribute checking
   - early cfg stripping
   - feature collection
   - implicit `core`/`std` extern injection when appropriate
   - expansion with early resolution in a fixed-point loop
   - builtin attribute checking
   - lang item collection
   - AST validation
   - feature gating
   - late name resolution
   - HIR lowering and optional HIR dumps
   - immutable name-resolution freeze
   - type resolution and variance solving
   - pattern checking
   - privacy checking
   - unsafe checking
   - const checking
   - optional borrow checking
   - code generation to GCC trees
   - lints, readonly checking, and metadata export
   - `ctx->write_to_backend()`

Expansion flow is especially important:
- `Session::expansion` sets up builtin prelude state, repeatedly runs `CfgStrip`, `Resolver2_0::Early`, and macro expansion until no changes occur or a recursion limit is reached, then emits unresolved macro errors, reports recursion-limit failures, performs AST desugaring passes, and ends with one extra `Resolver2_0::TopLevel` pass.

Extern-crate flow:
- `load_extern_crate` looks up already-loaded crates, consults `-frust-extern` overrides, opens package metadata or proc-macro-only crates, loads metadata into a parsed AST crate in `Analysis::Mappings`, records imported proc macros, then restores the original current crate number.

## Dependencies
- Includes a large fraction of the Rust frontend pipeline: parser, lexer, macro expansion, lowering, type checking, privacy, const/unsafe/borrow checking, feature handling, metadata import/export, name-resolution passes, cfg stripping, dumps, and attribute checking.
- Uses GCC globals and helper functions such as `saw_errors`, `line_table`, option flags, and target hook tables.
- Depends on `rust-target.h` for `targetrustm`.

## Integration points
- `rust-lang.cc` delegates almost all frontend behavior into this file through `Session`.
- `rust-object-export.cc` supplies the global `saw_errors()` signal used to short-circuit passes.
- `rust-linemap.cc` supplies the session's `Linemap`.
- Resolver passes, macro expander, HIR lowering, compile context, metadata exporter, and analysis passes all plug into the ordered pipeline defined here.
- `rust_add_target_info` in `rust-lang.cc` writes into `Session::options.target_data`.

## Risks
- The file is a large orchestrator with many hard-coded pass-order assumptions; subtle reordering could break macro expansion, resolution, or metadata emission.
- Early returns on `saw_errors()` are pervasive; partially initialized state in `Analysis::Mappings` must remain safe after aborted pipelines.
- Implicit crate injection is partly stubbed/commented out, especially prelude import insertion, indicating incomplete behavior.
- `compile_crate` depends on an environment variable/flag gate for experimental status; forgetting that gate changes user-visible behavior drastically.
- Extern-crate loading temporarily switches the current crate in mappings; failures must restore state correctly.

## Test/build signals
- Contains `rust_crate_name_validation_test` selftests under `CHECKING_P`.
- Emits many concrete diagnostics for invalid crate names, dump options, cfg syntax, metadata loading failures, recursion limits, and missing crates.
- Dump-file generation paths provide strong observable integration signals for stage-by-stage testing.
