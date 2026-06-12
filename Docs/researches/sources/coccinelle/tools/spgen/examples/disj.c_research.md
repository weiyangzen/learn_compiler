# Research: sources/coccinelle/tools/spgen/examples/disj.c

## Purpose
Demonstrates disjunction-heavy pattern cases for `spgen`, including both positive and negative match scenarios annotated in comments.

## Important APIs/Data Structures
- `main(int *arg)` with multiple `if` branches.
- Commented expectations identify which branches should or should not match.
- Calls include `some_function`, `this`, and assignments to `m`.

## Control Flow
The function exercises several structurally similar branches that differ in critical details, making it suitable for testing mixed match/patch disjunction logic.

## Dependencies
Pure C snippet; external functions are intentionally undeclared placeholders.

## Integration Points
This fixture maps directly onto `spgen`’s disjunction-splitting logic in `detect_patch`, `disj_generator`, and `rule_body`.

## Risks
Because it encodes expected behavior only in comments, its usefulness depends on matching tests or documentation interpreting those comments correctly.

## Test/Build Signals
The comments themselves are the signal: two branches are marked “should match” and others document expected non-matches.
