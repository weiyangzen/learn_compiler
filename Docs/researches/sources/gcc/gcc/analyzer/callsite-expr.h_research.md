# Research: sources/gcc/gcc/analyzer/callsite-expr.h

## Purpose
This header defines a compact identifier for “which expression at a callsite” a diagnostic or state transition refers to, plus a pretty-printer markup element for rendering that identity.

## Important APIs/Data Structures
- `class callsite_expr`
  - encodes one of: parameter, return value, or unknown
  - factories: `from_zero_based_param`, `from_return_value`
  - queries: `param_p`, `param_num`, `return_value_p`
  - declaration hooks: `get_param_tree`, `maybe_get_param_location`
- `class callsite_expr_element : public pp_element`
  - renders `return value`, `parameter N`, or `unknown`

## Control Flow
- The inline logic is minimal:
  - parameter identities are stored as one-based positive integers
  - return value is encoded as `0`
  - unknown is encoded as `-1`
- `callsite_expr_element::add_to_phase_2` emits the human-readable form into markup context, cloning the printer when it needs formatted parameter numbering.

## Dependencies
- Uses GCC pretty-print markup infrastructure.
- Uses `tree` and `location_t` in declarations for retrieving parameter identity from a `fndecl`.

## Integration Points
- `checker-event.cc` uses `callsite_expr` through state-transition objects to describe problematic values entering callees.
- The abstraction lets diagnostics refer to call arguments without storing raw trees everywhere.

## Risks
- The implementation for `get_param_tree` and `maybe_get_param_location` is not in this file set, so users of the header depend on external consistency for parameter lookup.
- The encoded integer scheme is simple but relies on all producers agreeing on zero-based input for parameters.

## Test/Build Signals
- The markup element gives an immediate presentation-level signal in path descriptions such as “parameter 1”.
- This is a small value object, so most validation is indirect through diagnostics that mention parameters or return values.
