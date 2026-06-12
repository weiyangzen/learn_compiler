# Research: sources/gcc/gcc/optinfo-emit-json.h

## Purpose
`optinfo-emit-json.h` declares the JSON writer used to serialize optimization records. It is the public interface between `optinfo` producers and the JSON output implementation.

## Important APIs/data structures
- `class optrecord_json_writer` is the central data structure.
- Public methods cover lifecycle and serialization entry points: `write`, `add_record`, `pop_scope`, `impl_location_to_json`, `location_to_json`, `profile_count_to_json`, `get_id_value_for_pass`, `pass_to_json`, `inlining_chain_to_json`, `optinfo_to_json`, and `add_pass_list`.
- Internal state is `m_root_tuple` for the top-level JSON value and `m_scopes` for nested optimization scopes.

## Control flow
- The header contains no executable flow, but its API implies a usage pattern: construct writer, `add_record` as passes emit `optinfo`, optionally `pop_scope` when nested scope records end, then `write` at shutdown.

## Dependencies
- Includes `json.h`.
- Forward-declares `optinfo`; the interface also depends on GCC types like `dump_impl_location_t`, `location_t`, `profile_count`, and `opt_pass`.

## Integration points
- Implemented by `sources/gcc/gcc/optinfo-emit-json.cc`.
- Consumed by `sources/gcc/gcc/optinfo.cc` indirectly through dump-context-driven optimization-record emission.
- Serves as the boundary between middle-end optimization reporting and external JSON tooling.

## Risks
- Because the class stores raw pointers to active scope arrays inside `m_scopes`, implementation changes must preserve object ownership carefully.
- The API exposes many serialization helpers publicly, so callers could depend on representation details rather than just `add_record`/`write`.

## Test/build signals
- The header itself has no tests.
- Correctness signals come from compilation against the implementation file and from the selftest coverage in `sources/gcc/gcc/optinfo-emit-json.cc`.
