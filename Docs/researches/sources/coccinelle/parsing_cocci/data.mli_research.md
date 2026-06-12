# Research: sources/coccinelle/parsing_cocci/data.mli

## Purpose
This interface publishes the shared parser-state contract used by the SmPL lexer, parser, and related parsing-time helper modules. It exists to keep the grammar file manageable while exposing the mutable hooks needed during parsing.

## Important APIs/Data Structures
- Type aliases exported for grammar convenience: `fresh`, `incl_iso`, `clt`, `line_type`, `meta_type`, `cstr_meta_type`, `list_meta_type`, `exp_meta_type`, `exp_bitfield_meta_type`, `cs`, and `nametypes`.
- Mode refs and parser state: `in_rule_name`, `in_meta`, `in_iso`, `in_generating`, `ignore_patch_or_match`, `in_prolog`, `saw_struct`, `inheritable_positions`.
- Callback refs covering every declared metavariable family plus parser lifecycle hooks.
- Special-name API: `add_special_name`, `get_special_name`, `remove_special_name`, `clear_special_names`, `set_define_params`, `clear_define_params`.

## Control Flow
- The interface exposes a mutable, callback-oriented design rather than opaque abstract types.
- `call_in_meta` is the notable structured helper; everything else is data or callback wiring that other modules drive.

## Dependencies
- Interface-level types depend on `Ast_cocci`, `Ast0_cocci`, and `Common`.
- The signatures show cross-cutting coupling to parser actions, script constraints, and C parser disambiguation.

## Integration Points
- The grammar and lexer can read/write parser state directly through this interface.
- Modules that install semantic actions or later consume accumulated script/format metadata depend on these exported refs and tables.

## Risks
- Broad exposure of mutable globals makes accidental cross-module interference possible.
- The interface does not encode initialization order, so correct usage depends on convention and parser bootstrap code.

## Test/Build Signals
- Interface drift is compile-time visible to every parser helper.
- Behavioral validation requires parser integration tests because most exported values are state holders rather than self-contained algorithms.
