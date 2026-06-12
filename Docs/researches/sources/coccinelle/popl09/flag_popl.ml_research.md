# Research: sources/coccinelle/popl09/flag_popl.ml

## Purpose
Defines mutable global flags that tune witness-marking behavior in the `popl09` CTL translation.

## Important APIs/Data Structures
Exports `mark_all : bool ref` and `keep_all_wits : bool ref`.

## Control Flow
There is no control flow beyond storing mutable booleans. Other modules read these refs to decide whether to keep witnesses universally and whether all terms or only modified ones should be witness-marked.

## Dependencies
No direct module dependencies beyond the OCaml runtime.

## Integration Points
Read by `popl09/popltoctl.ml` when constructing `CTL.Exists` and choosing between `CTL.Modif` and `CTL.Control`.

## Risks
Global mutable flags make behavior context-dependent and can complicate testing or concurrent reuse.

## Test/Build Signals
Compilation is trivial. Behavioral validation must come from tests that toggle the refs and inspect the generated formulas.
