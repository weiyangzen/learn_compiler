# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/GroundSort.ml

## Purpose
Implements a minimal ground-sort representation used elsewhere in Menhir's type-level machinery.

## Important APIs/data structures
The entire representation is `type sort = GArrow of sort list`. `star` is `GArrow []`, and `domain` extracts the argument list from a sort.

## Control flow
There is almost no control flow. `domain` pattern-matches once; `star` is a constant.

## Dependencies
None beyond the standard language runtime.

## Integration points
This module is a value-level encoding of sort structure. Its usefulness comes from callers that need a distinguished base sort and arrow domains.

## Risks
The representation is intentionally tiny and not abstract in the implementation, so semantic richness must come from callers. There is no codomain accessor, only the domain list embedded in `GArrow`.

## Test/build signals
Compilation is the main signal. Any misuse would show up in downstream sort-processing code rather than here.
