# Research: sources/cmake/Utilities/ast-grep/rules/cmstrcat-adjacent-literals.yml

## Purpose
This ast-grep rule defines the `cmstrcat-adjacent-literals` rewrite or lint policy for `Cpp` sources. It encodes one narrow refactoring or submission-safety rule as declarative tree-matching YAML rather than as imperative code.

## Important APIs/Data Structures
- Rule metadata: `id=cmstrcat-adjacent-literals`, `language=Cpp`, `severity=warning`.
- User-facing diagnostic: `Adjacent `cmStrCat` arguments which are string literals should be combined`.
- `rule:` is the structural matcher and may be combined with `constraints:`, `inside:`, `follows:`, `precedes:`, or `ignores:` to narrow the match surface.

## Control Flow
- ast-grep first evaluates the YAML matcher against the parsed C++ syntax tree and filters matches through any lexical constraints or helper utility matchers.
- There is no transformation stage beyond the base matcher; either the rule is report-only or the fix is a direct captured substitution.
- Path-level ignore rules prune selected test or utility areas so the rule does not fire where local exceptions are intentionally preserved.

## Dependencies
- The rule depends on ast-grep’s C++ grammar and YAML rule schema.
- It also depends on helper utils when `matches:` references names such as `cmhasprefix-call`, `cmstrcat-call`, `cmstrcat-arg`, or `string-literal`.

## Integration Points
- This file is one unit in the repository’s static-refactoring/lint layer under `Utilities/ast-grep/rules`.
- Its behavior is validated by the corresponding rule-test and snapshot files in the adjacent `rule-tests` tree.

## Risks
- Declarative AST rules are concise but sensitive to grammar node shapes; parser or style changes can cause under-matching or unexpected false positives.
- Because there is no imperative validation layer here, any matching mistake is discovered only through tests or downstream review.

## Test/Build Signals
- The matching test/build signal is the presence of paired rule-test YAML and snapshots that exercise valid, invalid, and fixed outputs.
- Severity also matters operationally: `warning` indicates surfaced lint, while `off` in the debug-removal rules suggests policy checks intended for opt-in submission workflows.
