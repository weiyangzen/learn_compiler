# Research: sources/coccinelle/tools/spgen/source/snapshot.mli

## Purpose
Publishes the snapshot-state operations required to synthesize context and disjunction rules.

## Important APIs/Data Structures
- Abstract `type t`
- Constructors and state updates: `make`, `set_mode_star`, `set_mode_context`, `inc_line`, `inc_star`, `skip`
- Output updates: `add`, `add_with_arity`
- Disjunction/position helpers: `init_disj_result`, `get_disj`, `set_disj_mode`, `do_freeze_pos`, `add_position`
- Generation guards: `set_no_gen`, `no_gen`, `do_whencode`
- Readers: `get_positions`, `get_result`

## Control Flow
The interface exposes a state-machine API while hiding the underlying record layout.

## Dependencies
Depends on `Detect_patch.t` and `Ast0_cocci.arity`.

## Integration Points
Used as the abstraction barrier between generation logic and state bookkeeping.

## Risks
Callers must respect sequencing semantics, especially around freeze/no-gen/disjunction toggles, because the abstract type prevents ad hoc repair.

## Test/Build Signals
Compilation and regression-generated output remain the practical checks.
