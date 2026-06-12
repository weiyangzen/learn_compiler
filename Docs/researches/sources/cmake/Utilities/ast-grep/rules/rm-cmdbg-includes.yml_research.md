# Research: sources/cmake/Utilities/ast-grep/rules/rm-cmdbg-includes.yml

## Purpose
This ast-grep rule defines the `rm-cmdbg-includes` rewrite or lint policy for `Cpp` sources. It encodes one narrow refactoring or submission-safety rule as declarative tree-matching YAML rather than as imperative code.

## Important APIs/Data Structures
- Rule metadata: `id=rm-cmdbg-includes`, `language=Cpp`, `severity='off'`.
- User-facing diagnostic: `"Remove `cmDebugTools.h` includes before submission"`.
- `rule:` is the structural matcher and may be combined with `constraints:`, `inside:`, `follows:`, `precedes:`, or `ignores:` to narrow the match surface.
- The rule is autofix-capable through `fix: ''`.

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
- Autofix rules that rewrite quoting or adjacent literals are especially sensitive to escaping edge cases.

## Test/Build Signals
- The matching test/build signal is the presence of paired rule-test YAML and snapshots that exercise valid, invalid, and fixed outputs.
- Severity also matters operationally: `warning` indicates surfaced lint, while `off` in the debug-removal rules suggests policy checks intended for opt-in submission workflows.
