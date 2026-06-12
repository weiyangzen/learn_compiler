# Research: sources/gcc/gcc/dumpfile.h

## Purpose
`dumpfile.h` is the public contract for GCC's dump infrastructure. It defines dump phases, flags, metadata wrappers, scope helpers, per-pass dump-file descriptors, and the API surface that optimization passes use to emit dump output and optimization information.

## Important APIs/data structures
- Enumerations:
  - `tree_dump_index`: built-in dump phases such as `TDI_original`, `TDI_gimple`, and aggregate selectors like `TDI_rtl_all`.
  - `dump_kind`: language/tree/RTL/IPA classification.
  - `dump_flag`: bitset covering classic dump formatting (`TDF_*`) and optimization-message semantics (`MSG_*` and priority bits).
  - `optgroup_flag`: `-fopt-info` pass-group selectors.
- `dump_file_info`: per-phase configuration/state, including suffix/switch names, per-pass and alternate filenames/streams, dump kind, flags, optgroup membership, and stream initialization state.
- Location/metadata wrappers:
  - `dump_user_location_t`: user-source location plus profile count/hotness.
  - `dump_impl_location_t`: compiler-source origin of the dump emission, defaulting to builtin file/line/function.
  - `dump_metadata_t`: bundle of dump flags plus implementation location.
  - `dump_location_t`: combined user/implementation location object.
- Public dump APIs: `dump_begin`, `dump_end`, `dump_printf`, `dump_printf_loc`, `dump_gimple_stmt`, `dump_generic_expr`, `dump_symtab_node`, `dump_dec`, `dump_hex`, `dump_basic_block`, `dump_function`.
- Scope helpers: `get_dump_scope_depth`, `dump_begin_scope`, `dump_end_scope`, `auto_dump_scope`, `AUTO_DUMP_SCOPE`.
- `gcc::dump_manager`: manager class that registers dump phases/passes, parses switches, computes filenames, opens/finishes streams, and applies `-fopt-info` options.

## Control flow
The intended usage pattern is:

1. GCC or a pass enables a dump phase through `gcc::dump_manager`.
2. A pass checks `dump_enabled_p()` before doing non-trivial dump work.
3. The pass emits content using `dump_*` calls with `dump_metadata_t`/`dump_location_t`.
4. Scope-aware callers can bracket nested work with `AUTO_DUMP_SCOPE` or manual `dump_begin_scope`/`dump_end_scope`.
5. `dump_begin`/`dump_end` manage direct phase streams for older dump styles, while the streamless `dump_*` APIs route through the active dump context.

The header also documents the split between immediate destinations (active dump streams) and consolidated destinations (optimization records built from `optinfo`).

## Dependencies
- `profile-count.h` for hotness information in `dump_user_location_t`.
- Many GCC core types are referenced by declaration: `tree`, `gimple`, `basic_block`, `symtab_node`, `opt_pass`, `poly_int`, and `FILE`.
- `kv_pair`/type traits support operator overloads and option tables defined in the implementation file.

## Integration points
- Included by optimization passes and IR utilities that emit dumps.
- Backed by `dumpfile.cc` for implementation and `dump-context.h` for structured emission.
- Interfaces with tree dumping (`dump_node`), CFG dumping (`dump_bb`), and pass registration.
- Encodes the command-line model used by `-fdump-*`, `-fopt-info-*`, and `-fsave-optimization-record` consumers.

## Risks
- The `dump_flag` bit space mixes formatting flags and message semantics; additions must preserve compatibility with existing option parsing and filtering.
- `dump_file_info` carries mutable stream and filename ownership state, so lifecycle mistakes can leak resources or corrupt shared dump destinations.
- RAII scope helpers are safe only if callers obey `dump_enabled_p()` guarding and balanced scoping assumptions.
- `dump_impl_location_t` relies on compiler builtin macros for accurate capture; portability behavior differs for older compilers.

## Test/build signals
- The header contains no tests itself, but its API is designed to support selftest-heavy consumers, especially the scope/location and itemized dump interfaces.
- Compile-time signals include format checking through `ATTRIBUTE_GCC_DUMP_PRINTF` and explicit template instantiation use for `dump_dec`.
- Successful integration requires matching option tables and dump phase tables in `dumpfile.cc`, which the header comments call out directly.
