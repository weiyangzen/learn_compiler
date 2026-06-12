# Research: sources/coccinelle/parsing_cocci/insert_plus.ml

## Purpose
This module attaches parsed `+` fragments onto the corresponding `-` or context tokens in an `Ast0_cocci` rule. It is the bridge between separate plus/minus trees and the final mixed tree representation used by later matching and isomorphism logic.

## Important APIs/data structures
- `collect_context`: finds root/context nodes that define merge regions.
- `type minus_join_point = Favored | Unfavored | Toplevel | Decl`: classifies attachment sites in minus/context code.
- `root_token_table`: maps context-root node indexes to offsets of unfavored tokens inherited from `Context_neg.minus_table`.
- `process_minus`: produces ordered streams of candidate join points from minus/context trees.
- `collect_plus_nodes`, `process_plus`: extract plus fragments and group adjacent fragments into line-based chunks keyed by AST node index.
- `merge_one`, `merge`: line-order merge algorithm that decides whether each plus chunk attaches before or after nearby minus join points.
- `reevaluate_contextness`: converts context nodes to mixed when attachments were added to their tokens.
- `insert_plus : Ast0_cocci.rule -> Ast0_cocci.rule -> bool -> unit`: top-level mutating entrypoint.

## Control flow
1. `insert_plus` records whether isomorphisms are empty and processes minus and plus trees independently.
2. `process_minus`:
   - seeds `root_token_table` from `Context_neg.minus_table`,
   - gathers context roots with `collect_context`,
   - visits each root to collect ordered join points while treating commas in optional/dots contexts as unfavored.
3. `process_plus`:
   - gathers plus nodes under the same context roots,
   - turns tokens and wrapped constructs into `Ast.anything`,
   - groups neighboring fragments by logical line adjacency with `find_neighbors`.
4. `merge` aligns plus groups and minus join-point streams by node index.
5. `merge_one` and helpers choose concrete attachment locations, fail when no attachable token exists, and special-case top-level and declaration contexts.
6. `reevaluate_contextness` revisits the modified minus tree to mark formerly pure context nodes as `MIXED` if attachments were inserted.

## Dependencies
- Uses `Ast_cocci`, `Ast0_cocci`, `Visitor_ast0`, and `Visitor_ast0_types` for traversal and mutation.
- Depends on `Context_neg.minus_table` to know which tokens are rooted or unfavored.
- Uses `Ast0toast` to convert `Ast0` nodes back into `Ast`-side `anything` values stored in token attachments.
- Calls `Pretty_print_cocci.print_anything` in debug/failure paths.

## Integration points
- Sits between parse-time context/minus separation and later passes that expect combined befaft token attachments.
- `insert_plus` mutates the minus tree in place; downstream phases read updated mcode cells rather than a separate merged structure.
- The `empty_isos` flag and comments show deliberate coordination with isomorphism processing, especially around attachment safety.
- `reevaluate_contextness` ensures later matching logic sees accurate context/mixed status after merge.

## Risks
- The file contains many “not possible” and `failwith` branches, so unexpected AST shapes abort processing.
- Attachment heuristics are line-based and sensitive to `attachable_start`/`attachable_end`; poorly structured semantic patches can trigger “no available token to attach to”.
- Plus case lines are explicitly unsupported (`mk_casedots` fails).
- Comments warn that some structures may interact badly with isomorphisms and recommend rewriting semantic patches to move plus code outward.
- The algorithm relies on mutable token cells and ordered join-point streams; ordering bugs can silently misattach code if invariants are violated.

## Test/build signals
- `verify` checks monotonic line ordering of collected minus tokens before merge, providing an internal consistency guard.
- Failure messages are detailed and line-numbered, which is a strong sign the module is validated through parser regression tests and user-reported parse errors.
- The `.mli` exports only `insert_plus`, so all internal stream-building machinery is intentionally hidden behind one mutation pass.
