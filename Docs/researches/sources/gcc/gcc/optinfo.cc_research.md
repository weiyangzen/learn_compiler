# Research: sources/gcc/gcc/optinfo.cc

## Purpose
`optinfo.cc` implements the lightweight ownership and re-emission behavior for optimization information bundles. It turns collected dump items into a stable `optinfo` object and defines how that object maps back onto dump streams and optimization-record consumers.

## Important APIs/data structures
- `optinfo_item` constructor/destructor own the text payload.
- `optinfo::kind_to_string` and `optinfo::kind_to_dump_flag` translate semantic kinds to text and `dump_flags_t`.
- `optinfo::add_item`, `optinfo::~optinfo`, `optinfo::emit_for_opt_problem`, `optinfo::handle_dump_file_kind`, and `optinfo_wants_inlining_info_p` are the key behaviors.

## Control flow
- `add_item` transfers ownership from `std::unique_ptr` into the internal `auto_vec`.
- `emit_for_opt_problem` first re-emits immediately to dump destinations through `dump_context::dump_loc_immediate` and `emit_item`, then forwards the whole `optinfo` to non-immediate destinations via `dump_context::emit_optinfo`.
- `handle_dump_file_kind` updates the stored `optinfo::kind` based on dump flags.
- `optinfo_wants_inlining_info_p` is a thin query into dump-context state.

## Dependencies
- Includes `optinfo-emit-json.h`, `dump-context.h`, pretty printers, GIMPLE/tree support, `cgraph.h`, and selftest infrastructure.
- Relies heavily on `dump_context::get()` for the actual destination logic.

## Integration points
- Implements the classes declared in `sources/gcc/gcc/optinfo.h`.
- Feeds JSON optimization-record emission indirectly via dump-context and `optrecord_json_writer`.
- Bridges dump APIs and optimization-problem re-emission logic used by diagnostic/reporting paths.

## Risks
- Ownership is manual after `unique_ptr::release`; the destructor must remain in sync with all item insertion paths.
- `handle_dump_file_kind` asserts that scope optinfos are handled separately, so call ordering matters.
- Re-emission duplicates output intentionally; callers need to understand that it targets both immediate and deferred destinations.

## Test/build signals
- No dedicated selftests appear in this file.
- Build/runtime signals come from successful compilation and from any tests that exercise dump-context optimization reporting and re-emission paths.
