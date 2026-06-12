# Research: sources/gcc/gcc/analyzer/call-summary.h

## Purpose
This header declares the abstraction for a stored call summary and the replay object that remaps summarized callee state into a specific caller context.

## Important APIs/Data Structures
- `class call_summary`
  - wraps `per_function_data *` plus terminal `exploded_node *`
  - provides state access, description generation, and dumps
- `class call_summary_replay`
  - wraps one `call_details`, target `function`, selected `call_summary`, and `extrinsic_state`
  - exposes conversion methods for summary `svalue`, `region`, and `binding_key`
  - stores summary-to-caller mapping caches

## Control Flow
- The header is primarily declarative.
- Replay is designed around repeated lazy conversion with memoization instead of one eager full-state transformation.

## Dependencies
- Includes `call-details.h`.
- Uses analyzer types such as `per_function_data`, `exploded_node`, `region_model_manager`, `store_manager`, `binding_key`, and `extrinsic_state`.

## Integration Points
- This is the public interface used by summary consumers elsewhere in the analyzer.
- The mapping APIs are granular so callers can replay only the parts of summary state they need.

## Risks
- The interface exposes a large amount of internal analyzer representation, which makes it powerful but hard to evolve.
- Because replay caches can map to `nullptr`, callers need to treat failed conversions as expected outcomes.

## Test/Build Signals
- Dump APIs suggest summary replay is expected to be debugged interactively during analyzer development.
- Strong compile-time coupling means representation changes tend to break loudly rather than silently.
