# Research: sources/coccinelle/parsing_cocci/iso_compile.ml

## Purpose
This module precompiles isomorphism alternatives by inserting hidden position metavariables onto equivalent tokens across variants. That preprocessing lets later isomorphism matching preserve or compare positional information consistently.

## Important APIs/data structures
- `type mcodeinfo = MetaName | Str | Cst | SAOp | FixOp | UnOp | ArOp | LogOp | CV | Sign | Struct | Store | Inc`: normalized token descriptor used to compare mcode leaves across variants.
- `sequence_tokens`: visitor that linearizes an `Ast0_cocci.anything` fragment into `(mcodeinfo * pos_ref)` pairs.
- `pctr`, `get_p`: allocate synthetic hidden position metavariable tags (`p0`, `p1`, ...).
- `process_info`: core alignment algorithm over grouped alternative token sequences.
- `process : Iso_pattern.isomorphism -> unit`: public entrypoint.

## Control flow
1. `process` walks every alternative in an isomorphism and extracts token sequences via `sequence_tokens`.
2. `process_info` then processes the resulting list-of-lists structure group by group.
3. If every token list in the current group is unary, it adds one shared hidden position variable to all tokens.
4. Otherwise it scans the first token list, searching for matching token descriptors in all sibling alternatives that are still position-compatible.
5. When a shared token is found, it allocates a fresh hidden variable and prepends it to each matched token’s position list.
6. Processing continues group-wise until all alternatives are annotated.

## Dependencies
- Depends on `Iso_pattern.isomorphism` for the isomorphism shape.
- Uses `Visitor_ast0`/`Visitor_ast0_types` to sequence mcodes from `Ast0_cocci`.
- Uses `Ast_cocci` and `Ast0_cocci` constructors to build hidden `MetaPos` tags.
- Uses `Common.inter_set` to avoid reusing conflicting position annotations.

## Integration points
- Runs before `Iso_pattern` matching/instantiation so the later phase can bind hidden position variables where all variants support it.
- Operates by side effect on token position references, not by returning a rewritten isomorphism.
- The hidden tags it injects are the same flavor `Iso_pattern` later inspects through `HiddenVarTag`.

## Risks
- Token alignment is heuristic: it compares token descriptors and takes the first available match in sibling alternatives, ignoring broader structural context.
- Position tagging is skipped if tokens already conflict with previously used hidden variables, so some variants may remain only partially annotated.
- The code assumes several AST tags are “not possible” as variable bindings; if isomorphism representation expands, these cases may fail.

## Test/build signals
- Deterministic token sequencing and explicit hidden-variable numbering make this phase suitable for golden tests, though none are in this file.
- The `.mli` exposes only `process`, keeping the compilation contract small.
- Comments explain the intended invariant for position-variable support, which is the main correctness signal available locally.
