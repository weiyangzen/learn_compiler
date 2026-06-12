# Research: sources/gcc/gcc/analyzer/call-info.h

## Purpose
This header declares the abstract metadata types used for custom exploded-graph edges that represent modeled outcomes of function calls.

## Important APIs/Data Structures
- `class call_info : public custom_edge_info`
  - owns call statement and callee identity
  - requires `print_desc`
  - provides `get_call_details`
- `class succeed_or_fail_call_info`
- Convenience abstract subclasses:
  - `success_call_info`
  - `failed_call_info`

## Control Flow
- No full runtime logic is defined here beyond trivial inline constructors.
- Intended usage is subclassing:
  - save callsite context at edge creation
  - later print a description and update the model when the edge is replayed

## Dependencies
- Depends on analyzer edge/path abstractions and `call_details`.
- Uses GCC `gcall`, `tree`, and `function` identities.

## Integration Points
- Known-function models derive from these classes to create alternate success/failure edges in the exploded graph.
- `call-info.cc` turns these objects into events on emitted checker paths.

## Risks
- The abstraction is broad; subclasses must get both model update semantics and user-facing wording right.
- The saved `gcall` reference ties edge metadata to the stability of the underlying GIMPLE.

## Test/Build Signals
- Success/failure wording is stable and easy to inspect in emitted analyzer paths.
- Any missing subclass implementation will fail at compile time because `print_desc` remains pure virtual.
