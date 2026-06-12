# Research: sources/automake/lib/Automake/Rule.pm

## Purpose
Implements Automake’s in-memory rule table: defining targets under conditions, detecting duplicate/ambiguous definitions, tracking suffix-rule reachability, and collecting factored dependencies/actions for generated Makefiles.

## Important APIs/Data Structures
Exports rule lookup and mutation functions (`rule`, `rrule`, `ruledef`, `rruledef`, `define`, `reset`, `depend`, `register_action`, `accept_extensions`, `register_suffix_rule`, `next_in_suffix_chain`, `suffixes`, `rules`) plus diagnostics helpers. State is held in `%_rule_dict`, `%dependencies`, `%actions`, `%_suffix_rules`, `%_suffix_rules_builtin`, `@_suffixes`, and `$KNOWN_EXTENSIONS_PATTERN`.

## Control Flow
`reset` seeds standard dependency buckets like install, clean, dist, and `.PHONY`. `define` rejects `FALSE` conditions, checks `$(EXEEXT)` aliasing, warns on GNU pattern rules, handles duplicated targets, computes the actual conditions to store through `_conditionals_for_rule`, creates `Automake::RuleDef` objects per surviving condition, then scans targets for suffix-rule patterns and updates the transitive suffix graph. `register_suffix_rule` incrementally maintains shortest known transformation paths between extensions.

## Dependencies
Builds on `Automake::Item`, `Automake::RuleDef`, `Automake::DisjConditions`, `Automake::Condition`, `Automake::Options`, and Automake’s channel modules.

## Integration Points
The rule table is a direct peer of `Automake::Variable`; both use shared condition algebra and location-tracked definition objects. `Automake::Options::option('no-exeext')` changes duplicate-target diagnostics. The distributed `.am` fragments listed in `sources/automake/lib/am/local.mk` are likely sources of `RULE_AUTOMAKE` definitions referenced via the `source` field.

## Risks
Conditional-rule ambiguity handling is partly heuristic for Automake-owned rules, because not all generators propagate conditions precisely. The suffix-closure logic is subtle and path-length sensitive; a bug there would silently miscompute inference chains. Duplicate target handling intentionally treats some cases as warnings rather than hard failures, so downstream behavior can still depend on make implementation quirks.

## Test/Build Signals
The code embeds many portability and override diagnostics: GNU `%` pattern rules, POSIX inference-rule limits, `$(EXEEXT)` clashes, and user-vs-Automake target overrides. `reset`’s seeded dependency categories show what generated targets the build expects to aggregate. Distribution is declared in `sources/automake/lib/Automake/local.mk`.
