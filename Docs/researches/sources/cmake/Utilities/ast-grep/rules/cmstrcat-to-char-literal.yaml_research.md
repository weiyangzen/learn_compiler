# Research: sources/cmake/Utilities/ast-grep/rules/cmstrcat-to-char-literal.yaml

## Purpose
This ast-grep rule defines the `cmstrcat-to-char-literal` rewrite or lint policy for `Cpp` sources. It encodes one narrow refactoring or submission-safety rule as declarative tree-matching YAML rather than as imperative code.

## Important APIs/Data Structures
- Rule metadata: `id=cmstrcat-to-char-literal`, `language=Cpp`, `severity=warning`.
- User-facing diagnostic: `"`cmStrCat` string literal arguments which can be char literals should be"`.
- `rule:` is the structural matcher and may be combined with `constraints:`, `inside:`, `follows:`, `precedes:`, or `ignores:` to narrow the match surface.
- `transform:` defines intermediate replacements used to construct a safe autofix: `ARG`, `ARG_CHANGE_QUOTE`, `ARG_ESCAPE_SINGLE_QUOTE`, `ARG_OUT`.
- The rule is autofix-capable through `fix: $ARG_OUT`.

## Control Flow
- ast-grep first evaluates the YAML matcher against the parsed C++ syntax tree and filters matches through any lexical constraints or helper utility matchers.
- For fixable matches, the engine runs the declared transformation pipeline in order to derive replacement text from captured metavariables before applying `fix:`.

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
