# Research: sources/gcc/gcc/rust/rust-lang.cc

## Purpose
Implements the GCC language-hook bridge for the Rust frontend. It initializes the frontend, wires option handling and parsing into `Rust::Session`, publishes attribute tables and type hooks, and registers frontend selftests.

## Important APIs/data structures
- `rust_add_target_info(const char*, const char*)`: target hook callback bridge into `Session::options.target_data`.
- Language-hook implementations:
  - `grs_langhook_init`
  - `grs_langhook_option_lang_mask`
  - `grs_langhook_init_options_struct`
  - `grs_langhook_parse_file`
  - `grs_langhook_type_for_mode`
  - `grs_langhook_builtin_function`
  - `grs_langhook_global_bindings_p`
  - `grs_langhook_pushdecl`
  - `grs_langhook_getdecls`
  - `grs_langhook_handle_option`
  - `grs_langhook_post_options`
  - `grs_langhook_gimplify_expr`
  - `grs_langhook_eh_personality`
- Utility/glue:
  - `convert(tree type, tree expr)`
  - `rust_preserve_from_gc(tree)`
  - `rust_localize_identifier(const char*)`
- Global state:
  - `lang_tree_node` union definition
  - `static GTY(()) tree rust_gc_root`
  - `grs_langhook_attribute_table[]`
  - `struct lang_hooks lang_hooks = LANG_HOOKS_INITIALIZER`
- Selftest entry: `selftest::run_rust_tests()`

## Control flow
GCC enters through the language hooks:
1. `grs_langhook_init` builds common GCC tree nodes, configures MPFR precision and EH cleanup behavior, then initializes the singleton `Rust::Session`.
2. `grs_langhook_init_options_struct` sets Rust-specific default options such as wrapping arithmetic, warnings, and exceptions, then lets `Session` initialize language options.
3. `grs_langhook_handle_option` translates generic GCC option dispatch into `Session::handle_option`.
4. `grs_langhook_parse_file` delegates compilation input processing to `Session::handle_input_files`.
5. Additional hooks answer GCC queries for type mapping, gimplification of static chains, attribute tables, and EH personality symbols.

The file concludes by redefining many `LANG_HOOKS_*` macros and instantiating `lang_hooks`, which is the formal registration point GCC uses.

## Dependencies
- Includes broad GCC frontend/middle-end headers plus Rust frontend headers such as `rust-system.h`, `rust-diagnostics.h`, `rust-session-manager.h`, `rust-target.h`, and parser/selftest utilities.
- References attribute tables defined in `rust-attribs.cc`.
- Depends on GCC globals like `num_in_fnames`, `in_fnames`, option flags, and quote/debug infrastructure.

## Integration points
- This is the central integration layer between GCC and the Rust frontend.
- Delegates almost all Rust-specific session/state behavior to `rust-session-manager.cc`.
- Exposes target hooks through `rust_add_target_info` so target backends can populate Rust `cfg`-style data.
- Registers frontend selftests, including crate-name validation and cfg/privacy/parser tests.

## Risks
- Several hooks intentionally return stub or unreachable behavior (`pushdecl`, `getdecls`, `global_bindings_p` assumptions), so GCC code paths that depend on fuller language-hook behavior could misbehave on unusual toolchain configurations.
- `convert(tree, tree)` duplicates conversion logic specialized for Rust/GCC needs and ends in `rust_unreachable` for unsupported cases.
- Comments note header-order fragility and C++14 requirements, indicating build sensitivity.

## Test/build signals
- Selftest integration is explicit under `CHECKING_P` via `LANG_HOOKS_RUN_LANG_SELFTESTS`.
- Build-time failures would occur if attribute tables or session APIs do not match their declarations.
- The file contains a compile-time C++ version check requiring C++14 or newer.
