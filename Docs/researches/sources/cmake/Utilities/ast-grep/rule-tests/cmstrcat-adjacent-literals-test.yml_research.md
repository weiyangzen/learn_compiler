# Research: sources/cmake/Utilities/ast-grep/rule-tests/cmstrcat-adjacent-literals-test.yml

## Purpose
This YAML file defines executable ast-grep test cases for rule `cmstrcat-adjacent-literals`. It specifies example code snippets that must remain accepted (`valid`) or be flagged/rewriteable (`invalid`) so the rule’s behavior stays stable across grammar or rule changes.

## Important APIs/Data Structures
- `id=cmstrcat-adjacent-literals` links the test file to a specific rule definition.
- The file enumerates approximately 1 valid example(s) and 1 invalid example(s).
- `valid:` cases are negative assertions that must not match; `invalid:` cases are positive assertions that should trigger the rule and, when applicable, feed snapshot-based autofix verification.

## Control Flow
- The test runner loads this YAML, resolves the rule by `id`, and evaluates each snippet under the C++ parser.
- Valid snippets confirm the matcher does not overreach, while invalid snippets confirm the rule still detects its intended anti-patterns.

## Dependencies
- The file depends on the corresponding rule YAML and ast-grep’s rule-test harness format.
- For fixable rules, it also pairs with a snapshot file under `rule-tests/__snapshots__` to verify the rewritten output.

## Integration Points
- This is part of the regression harness surrounding the ast-grep rule set in `Utilities/ast-grep`.

## Risks
- Because tests are example-based, gaps in the fixture set can miss edge cases even when all listed snippets pass.
- Very small fixture files are easy to keep passing while real-world syntax patterns drift outside the covered shapes.

## Test/Build Signals
- Passing rule tests for both valid and invalid sections are the direct signal.
- A mismatch between this file and its snapshot counterpart usually indicates either a rule behavior change or an intentional fix-output update that was not rebaselined.
