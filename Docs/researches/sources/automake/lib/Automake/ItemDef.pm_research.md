# Research: sources/automake/lib/Automake/ItemDef.pm

## Purpose
Provides the minimal base object for concrete definition records, carrying shared metadata for both variable and rule definitions.

## Important APIs/Data Structures
Instances contain `comment`, `location`, and `owner`. The public surface is `new`, `comment`, `location`, and `owner`.

## Control Flow
`new` just blesses the metadata hash; all policy lives in subclasses. Accessor methods are straight field reads with no transformation.

## Dependencies
Uses `Carp` but does not currently perform runtime checks in the shown code. It assumes callers provide valid `Automake::Location` objects and owner constants.

## Integration Points
`Automake::VarDef` extends it with variable value, assignment type, pretty-print style, and seen state. `Automake::RuleDef` extends it with target name and source fragment path. This file is part of the distributed Perl library set in `sources/automake/lib/Automake/local.mk`.

## Risks
There is no validation of owner or location types here, so misuse is only caught later in subclass consumers. Because comments are stored verbatim, output quality depends on callers normalizing newlines before construction.

## Test/Build Signals
Its role is structural rather than behavioral; the strongest signal is that both `VarDef.pm` and `RuleDef.pm` subclass it directly. Distribution is controlled by `dist_perllib_DATA`.
