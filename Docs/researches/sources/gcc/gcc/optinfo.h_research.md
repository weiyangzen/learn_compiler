# Research: sources/gcc/gcc/optinfo.h

## Purpose
`optinfo.h` defines GCC’s structured optimization-information container: a bundle of items collected from dump APIs and later emitted to optimization-report destinations such as saved optimization records.

## Important APIs/data structures
- `class optinfo` stores a `dump_location_t`, `kind`, owning pass pointer, and `auto_vec<optinfo_item *>`.
- `enum class optinfo::kind` distinguishes `success`, `failure`, `note`, and `scope`.
- `class optinfo_item` stores item `kind`, `location_t`, and owned text, with supported kinds `text`, `tree`, `gimple`, and `symtab_node`.
- Public APIs include location/pass/item accessors, `add_item`, `emit_for_opt_problem`, `kind_to_string`, `kind_to_dump_flag`, and the global query `optinfo_wants_inlining_info_p`.

## Control flow
- The header documents the lifecycle: dump calls build a pending `optinfo`, `dump_*_loc` boundaries or pass transitions flush it, and enabled destinations consume the resulting item stream.
- The only executable flow in the header is the trivial inline constructor/accessors.

## Dependencies
- Depends on dump-context types such as `dump_location_t`, `dump_user_location_t`, `dump_impl_location_t`, `dump_flags_t`, and `profile_count`.
- Forward-declares `opt_pass`, `optinfo_item`, and `dump_context`.

## Integration points
- Implemented in `sources/gcc/gcc/optinfo.cc`.
- Serialized to JSON through `sources/gcc/gcc/optinfo-emit-json.h`/`.cc`.
- Designed as the richer internal representation behind the `dump_*` APIs mentioned in the file comment.

## Risks
- The representation stores raw pointers in `auto_vec`, so ownership rules are important.
- The header explicitly says building optinfo items is non-trivial and should be guarded by `optinfo_enabled_p()`, indicating nontrivial runtime cost.
- Scope records have special semantics, so consumers must distinguish them from normal note/success/failure records.

## Test/build signals
- No selftests live in this header.
- Reliability depends on dump-path tests and the JSON selftest in `sources/gcc/gcc/optinfo-emit-json.cc`.
