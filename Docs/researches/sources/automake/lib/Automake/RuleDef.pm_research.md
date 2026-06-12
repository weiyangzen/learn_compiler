# Research: sources/automake/lib/Automake/RuleDef.pm

## Purpose
Stores one concrete rule definition, including where it came from and who owns it, for use inside `Automake::Rule`.

## Important APIs/Data Structures
Exports owner constants `RULE_AUTOMAKE` and `RULE_USER`. Inherits `comment`, `location`, and `owner` from `Automake::ItemDef`, then adds `source` and `name` with accessors `source` and `name`.

## Control Flow
`new` wraps base metadata construction, stores the defining source fragment path and target name, and returns the object. All later behavior is read-only access through accessors.

## Dependencies
Uses `Automake::ItemDef`, `Automake::ChannelDefs`, `Carp`, and `Exporter`.

## Integration Points
`Automake::Rule` constructs `RuleDef` objects inside `define` and later reads `owner`, `location`, `source`, and `name` when diagnosing overrides or redefinitions. The `source` field ties runtime rule records back to distributed `.am` fragments from `sources/automake/lib/am/local.mk` or user `Makefile.am` input.

## Risks
No validation ensures `source` names correspond to real files or that `owner` is one of the exported constants. Since comments are stored but rule bodies are not, duplicate-target analysis cannot compare actual recipes and therefore stays conservative.

## Test/Build Signals
The module’s constants define the ownership split that drives many warnings in `Rule.pm`. It is shipped through `dist_perllib_DATA`.
