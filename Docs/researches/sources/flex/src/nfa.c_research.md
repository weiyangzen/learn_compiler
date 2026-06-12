# Research: sources/flex/src/nfa.c

## Purpose
This file builds and annotates the nondeterministic finite automata used as the intermediate representation for flex rules. Parser actions call into it to create states, concatenate fragments, branch alternatives, encode repetition, and finalize rules before later DFA construction.

## Important APIs/Data Structures
- Core constructors and combinators:
  - `mkstate`
  - `mkxtion`
  - `link_machines`
  - `mkbranch`
  - `mkor`
  - `mkclos`
  - `mkposcl`
  - `mkopt`
  - `mkrep`
  - `copysingl`
  - `dupmachine`
- Rule finalization and annotation:
  - `new_rule`
  - `finish_rule`
  - `add_accept`
  - `mark_beginning_as_normal`
- Debugging:
  - `dumpnfa`
- Shared state arrays:
  - `firstst`, `lastst`, `finalst`
  - `transchar`, `trans1`, `trans2`
  - `accptnum`, `assoc_rule`, `state_type`

## Control Flow
1. `parse.y` grammar actions create primitive machines with `mkstate()` and combine them with `link_machines()`, `mkor()`, `mkbranch()`, and repetition helpers.
2. `new_rule()` advances rule counters and resets rule-specific state before a rule body is parsed.
3. `finish_rule()` marks accepting states, handles trailing-context bookkeeping, and ties the completed machine into the current rule metadata.
4. `add_accept()` may insert an extra epsilon state if the natural final state cannot safely host the accepting number.
5. Debug or trace flows can call `dumpnfa()` to print the full automaton.

## Dependencies
- Includes `flexdef.h`.
- Relies on parser-maintained globals such as rule counters, trailing-context flags, and start-condition state.
- Provides machine fragments consumed later by DFA construction and table-compaction stages.

## Integration Points
- `parse.y` is the primary caller for nearly every constructor in this file.
- State arrays populated here feed directly into the subset-construction and table-generation code elsewhere in the generator.
- Trailing-context and rule-type annotations created here influence diagnostics and performance warnings in higher layers.

## Risks
- The code depends on subtle invariants around epsilon states and accepting-state placement; mistakes cause semantic miscompilation rather than obvious crashes.
- Trailing-context handling is especially delicate because `finish_rule()` must preserve both matching behavior and later backup code generation.
- Many routines mutate parallel global arrays indexed by state number, so allocation-growth bugs can corrupt multiple dimensions of automaton state at once.

## Test/Build Signals
- Regular-expression feature tests, especially alternation, closure, bounded repeats, start conditions, and trailing context, all exercise this file heavily.
- Performance-report and backup-related test cases are useful signals because they depend on accurate rule metadata and automaton shape.
- `dumpnfa()` existing as a dedicated debug path suggests this file has historically required structural debugging during regressions.
