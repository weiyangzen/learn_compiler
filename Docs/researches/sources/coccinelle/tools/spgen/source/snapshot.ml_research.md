# Research: sources/coccinelle/tools/spgen/source/snapshot.ml

## Purpose
Encapsulates mutable-looking generation state as an immutable record threaded through rule-body synthesis.

## Important APIs/Data Structures
- Local `arity` and `mode` types
- Record `t` storing result maps, current line/mode, disjunction state, position counters, and whencode/no-gen flags
- State transformers such as `set_mode_star`, `inc_line`, `skip`, `add`, `add_position`, `init_disj_result`, `set_disj_mode`, `do_freeze_pos`, `do_whencode`, `get_result`

## Control Flow
Callers build a fresh snapshot with `make`, thread it through generator functions, and then read back position names plus one or two generated string-list results.

## Dependencies
Uses `Ast0_cocci`, `Common.IntMap`, `Set.Make(String)`, `Detect_patch`, and `Globals`.

## Integration Points
This is the core state carrier used by `rule_body.ml`, `disj_generator.ml`, and `position_generator.ml`.

## Risks
The module encodes subtle state interactions, especially around `freeze_pos`, `disj_mode`, and `no_gen_mode`. Nested disjunctions are explicitly called out as error-prone.

## Test/Build Signals
No local tests. Failures tend to appear as malformed generated rule layout, wrong position numbering, or incorrect split-disjunction output.
