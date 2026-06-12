# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/nonTerminalDefinitionInlining.ml

## Purpose
`nonTerminalDefinitionInlining.ml` expands `%inline` nonterminal definitions directly into their use sites, then removes the inlined rules from the grammar. It preserves semantic-action variable and position semantics while avoiding capture.

## Important APIs/data structures
The only exported API is `inline`. Internally it uses `NoInlining`, color states `BeingExpanded | Expanded of 'a` for cycle detection, name-set logic, `rename_sw_outer` and `rename_sw_inner` for keyword rewrites during inlining, `rename` for producer alpha-renaming, and `expand_branch`/`expand_rule` for recursive expansion under the `ListMonad`.

## Control flow
The pass memoizes expansion state per inlineable nonterminal. For each branch, it searches for the first inlineable producer, validates that no producer attributes are attached, expands the callee rule recursively, alpha-renames inlined producers to avoid clashes, computes rewritten start/end/before-end positional subjects, renames both outer and inner actions, and composes the actions through `Action.compose`. It also enforces `%prec` restrictions, detects inline cycles, forbids `%inline` in Coq mode, filters inlined-away `types` and `on_error_reduce` declarations, and warns when such declarations become ineffective.

## Dependencies
It depends on `Stdcompat`, `Keyword`, `UnparameterizedSyntax`, `ListMonad`, `Action`, `ChopInlined`, `Settings`, `Error`, and name/set utilities.

## Integration points
This pass relies on `keywordExpansion` having already removed raw `$startpos`/`$endpos` forms except the internalized cases it knows how to rename. It also affects downstream precedence handling, `%on_error_reduce`, and code generation by physically removing inline rules.

## Risks
Inlining semantics are delicate. Position preservation for epsilon/non-epsilon cases depends on carefully computed `startp`, `endp`, and `beforeendp`. The transformation is recursive and stateful; mistakes can cause capture, semantic-action corruption, or silent precedence changes. Coq mode has a hard error path.

## Test/build signals
The implementation emits explicit grammar warnings for ineffective `%on_error_reduce` on inlined symbols and hard errors for inline cycles or illegal `%prec` usage. Grammars with nested `%inline`, epsilon productions, and positional keywords are the strongest regression indicators.
