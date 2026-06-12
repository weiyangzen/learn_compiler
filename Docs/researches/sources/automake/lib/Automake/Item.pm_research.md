# Research: sources/automake/lib/Automake/Item.pm

## Purpose
Defines the common container model for named Automake entities that may have multiple conditional definitions. `Automake::Variable` and `Automake::Rule` both inherit from it.

## Important APIs/Data Structures
Instances store `name`, `defs`, and `conds`. Key methods are `new`, `name`, `def`, `rdef`, `set`, `conditions`, and `not_always_defined_in_cond`. `defs` maps a condition object to a definition object; `conds` keeps the condition objects themselves for later traversal.

## Control Flow
`set` records both the definition and its condition. `def` performs a hot-path hash lookup and returns false on missing entries. `rdef` turns a missing lookup into an internal Automake error. `conditions` lifts the stored condition set into an `Automake::DisjConditions` object, and `not_always_defined_in_cond` computes uncovered subconditions by subtracting existing coverage from a requested condition.

## Dependencies
Uses `Automake::DisjConditions` for condition algebra and `Automake::ChannelDefs` for `prog_error`.

## Integration Points
`Automake::Variable` and `Automake::Rule` both use this storage model and inherit its conditional-coverage logic. Any diagnostic about missing definitions in those subclasses ultimately depends on `Item`’s `rdef` and `conditions` behavior.

## Risks
The code relies on object stringification as hash keys, so condition identity must remain canonical. `not_always_defined_in_cond` assumes `DisjConditions` and `Condition` implication logic is correct; if that layer is wrong, higher-level ambiguity checks will misfire.

## Test/Build Signals
The POD embeds a worked conditional-definition example that defines the intended behavior for `not_always_defined_in_cond`. Shipping is declared by `sources/automake/lib/Automake/local.mk`.
