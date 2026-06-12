# Research: sources/gcc/gcc/analyzer/call-details.h

## Purpose
This header declares the main helper object used by analyzer call modeling code to inspect a specific callsite and update the region model consistently.

## Important APIs/Data Structures
- `class call_details`
  - model/context accessors
  - LHS/result helpers
  - argument classification helpers (`arg_is_pointer_p`, `arg_is_size_p`, `arg_is_integral_p`)
  - argument value/tree/region accessors
  - function lookup and attribute lookup
  - dump/text-art helpers
  - string and overlap validation hooks
- `struct call_arg_details`: compact argument identity bundle for diagnostics and deduplication.

## Control Flow
- The header itself is declarative.
- Typical usage is:
  - construct from `gcall`, model, and context
  - inspect arguments/LHS
  - mutate the model or emit warnings
  - optionally dump for debugging

## Dependencies
- Includes `pending-diagnostic.h`.
- Uses GCC GIMPLE/tree types and many analyzer forward-declared concepts such as `region_model`, `svalue`, `region`, `uncertainty_t`, and text-art widgets.

## Integration Points
- Known-function models, state machines, and custom edge generators depend on this API rather than working with raw `gcall` plus model state directly.
- `call_arg_details` gives pending diagnostics a stable-ish equality key for a problematic argument at a callsite.

## Risks
- The class exposes many analyzer internals, so it is convenient but also a coupling hotspot.
- Because it stores references/pointers into transient analyzer state, callers must respect the surrounding object lifetimes.

## Test/Build Signals
- The breadth of the API suggests many analyzer tests indirectly exercise it through modeled library calls.
- Dump helpers are a direct inspection tool during failing analyzer regressions.
