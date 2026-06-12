# Research: sources/coccinelle/parsing_cocci/ast0toast.mli

## Purpose
`ast0toast.mli` defines the public contract for converting parser-level `Ast0_cocci` nodes into semantic `Ast_cocci` nodes. It exposes both whole-rule entry points and fine-grained fragment converters, making the lowering logic reusable across full parsing and isolated fragment handling.

## Important APIs/Data Structures
The main API is `ast0toast : string -> Ast_cocci.dependency -> string list -> Ast_cocci.exists -> Ast0_cocci.rule -> bool list -> Ast_cocci.ruletype -> Ast_cocci.rule`. Secondary entry points include `ast0toast_toplevel` and per-node converters such as `ident`, `expression`, `statement`, `typeC`, `declaration`, `field`, `parameter_list`, `top_level`, `convert_info`, and `constraints`. The interface shows that list-like parser nodes are systematically converted through `Ast_cocci.dots`.

## Control Flow
The signature implies two usage modes: either convert an entire rule with rule metadata attached, or convert standalone fragments for downstream assembly. The presence of `convert_info` and `constraints` in the public surface also suggests consumers may need direct access to token metadata and constraint lowering separate from whole-rule conversion.

## Dependencies
The interface directly depends on both `Ast0_cocci` and `Ast_cocci` types. Its function signatures also expose rule-level concepts like `dependency`, `exists`, and `ruletype`, so callers must already operate in the semantic-patch compilation pipeline rather than treating this as a generic AST mapper.

## Integration Points
Anything producing `Ast0_cocci` can call into this module to obtain `Ast_cocci`. The fragment-level functions are especially useful for code that manipulates top-level isomorphism payloads or partial parse results before assembling a full rule. The interface also constrains `ast0toast.ml`: any internal refactor must preserve these conversion entry points and their types.

## Risks
Because the interface exposes many low-level converters, it couples external code to the exact `Ast0_cocci` and `Ast_cocci` node taxonomy. Any AST evolution therefore risks widespread breakage unless the converter layer preserves compatibility or all callers are updated in sync.

## Test/Build Signals
The interface is compact but high-signal: the large number of exported converters indicates broad reuse and high recompilation impact when it changes. There are no usage examples or invariants in comments beyond type signatures, so behavioral confidence must come from integration tests around parser lowering rather than interface-local documentation.
