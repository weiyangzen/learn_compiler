# Research: sources/coccinelle/ctl/ast_ctl.mli

## Purpose
Implements or exposes OCaml module functionality inside the Coccinelle codebase.

## Important APIs/Data Structures
types/modules: `strict`, `keep_binding`, `('pred, 'mvar, 'anno) generic_ctl`, `('mvar, 'value) generic_subst`, `('mvar, 'value) generic_substitution`, `('state, 'subst, 'anno) generic_witnesstree`, `'a modif` functions/values: `type`, `of`

## Control Flow
Behavior is expressed through standard OCaml definitions, pattern matching, and helper functions. For interface files, the control role is to constrain what clients can depend on.

## Dependencies
Depends on the OCaml modules it opens or references directly and on the library build ordering of its subtree.

## Integration Points
Integrates with the surrounding OCaml subsystem through signatures, functors, and shared utility modules.

## Risks
Tight type and signature coupling means even small API changes can ripple across many dependent modules.

## Test/Build Signals
Successful type-checking and library builds are the primary signals for these files.
