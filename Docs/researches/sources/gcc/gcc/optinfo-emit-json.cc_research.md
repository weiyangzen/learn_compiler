# Research: sources/gcc/gcc/optinfo-emit-json.cc

## Purpose
`optinfo-emit-json.cc` implements JSON emission for optimization records. It serializes `optinfo` objects, pass metadata, source locations, profile counts, and scope nesting into an in-memory JSON tuple and writes it to a gzip-compressed `.opt-record.json.gz` file.

## Important APIs/data structures
- Core type is `optrecord_json_writer`, declared in `sources/gcc/gcc/optinfo-emit-json.h`.
- Important methods are `write`, `add_record`, `pop_scope`, `impl_location_to_json`, `location_to_json`, `profile_count_to_json`, `pass_to_json`, `inlining_chain_to_json`, `optinfo_to_json`, and `add_pass_list`.
- State is kept in `m_root_tuple` and `m_scopes`, where `m_scopes` tracks the current nested JSON array for scope records.

## Control flow
- The constructor seeds the top-level JSON tuple with metadata, pass descriptions, and the top-level records array.
- `add_record(const optinfo&)` converts an `optinfo` to JSON, appends it to the current scope, and pushes a child scope when the record kind is `scope`.
- `pop_scope` unwinds nested record scopes.
- `write` pretty-prints the accumulated JSON and writes it through zlib to `dump_base_name + ".opt-record.json.gz"`.
- `optinfo_to_json` walks every `optinfo_item`, converting text/tree/gimple/symtab items and attaching pass, count, location, function, and inlining-chain metadata.

## Dependencies
- Includes GCC IR/location infrastructure (`tree.h`, `gimple.h`, `tree-pass.h`, `cgraph.h`, `langhooks.h`, `dump-context.h`) plus `json.h`, `pretty-print.h`, and `<zlib.h>`.
- Uses global compiler context such as `lang_hooks`, `pkgversion_string`, `version_string`, `TARGET_NAME`, `current_function_decl`, `dump_base_name`, and `g->get_passes()`.

## Integration points
- Consumes `optinfo` objects produced by dump-context logic from `sources/gcc/gcc/optinfo.cc`/`optinfo.h`.
- Exposes pass IDs that relate optimization records back to the pass manager.
- The output file is a persistent artifact for optimization-report tooling outside the compiler process.

## Risks
- Records are buffered in memory until `write`, so large optimization-record streams can increase memory pressure.
- Scope management depends on balanced `add_record(scope)` and `pop_scope()` calls.
- Location handling is careful but partial; comments note TODOs around richer location capture and command-line metadata.

## Test/build signals
- Contains a `CHECKING_P` selftest: `test_building_json_from_dump_calls`, exercised by `optinfo_emit_json_cc_tests()`.
- Build signal also includes successful linking against zlib and correct JSON serialization support.
