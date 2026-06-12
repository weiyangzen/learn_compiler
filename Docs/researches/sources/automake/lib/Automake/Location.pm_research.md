# Research: sources/automake/lib/Automake/Location.pm

## Purpose
Tracks source positions plus nested inclusion/context stacks so Automake diagnostics can report both the immediate location and the chain that led there.

## Important APIs/Data Structures
Instances store `position` and `contexts`. Core methods are `new`, `set`, `get`, `push_context`, `pop_context`, `get_contexts`, `clone`, `dump`, `serialize`, and `deserialize`.

## Control Flow
`push_context` saves the current position alongside a textual context description, then clears the current position for the next nested source. `pop_context` restores the previous location. `clone` deep-copies the context stack. `serialize` flattens the object into a sentinel-terminated list, and `deserialize` rebuilds it from a queue by reading pairs until `undef`.

## Dependencies
The module is self-contained in this subset.

## Integration Points
`Automake::ItemDef`, `Automake::VarDef`, and `Automake::RuleDef` store `Location` objects, so nearly every variable/rule warning in this subset depends on it. `Automake::Options` also stores option-definition locations. The POD explicitly says it is suitable input for `Automake::Channels::msg`.

## Risks
`deserialize` trusts queue ordering and sentinel placement; malformed queue content silently produces wrong context stacks. `push_context` temporarily clears `position`, so callers must reestablish the nested location before emitting diagnostics.

## Test/Build Signals
The POD contains a full nested-include example and serialization example, which act as behavioral specifications. The file is shipped through `sources/automake/lib/Automake/local.mk`.
