# Research: sources/coccinelle/parsing_c/unparse_cocci.mli

## Purpose
`unparse_cocci.mli` specifies the public API for rendering SmPL/Coccinelle fragments. It exposes the minimal types and callback-driven entry point required by the C unparser and header-rule generator without revealing the internal recursive printer structure.

## Important APIs/Data Structures
- `exception CantBeInPlus`
  Signals that the caller asked to print a construct that is illegal in plus-generation mode.
- `type pos = Before | After | InPlace`
  Placement mode for inserted/generated fragments relative to surrounding code.
- `type nlhint = StartBox | EndBox | SpaceOrNewline of string ref`
  Formatting hints attached to emitted tokens and interpreted by downstream consumers.
- `pp_list_list_any`
  Signature accepts:
  - `Ast_c.metavars_binding list`,
  - a SmPL token printer `(string -> line -> lcol -> rcol -> nlhint option -> unit)`,
  - raw C-info and spacing callbacks,
  - arity/barrier/indent/unindent/eat-space hooks,
  - `bool` generation mode,
  - `Ast_cocci.anything list list`,
  - `pos`.

## Control Flow
- There is no implementation logic in the interface, but the signature reveals the execution model:
  - callers stream output through callbacks rather than receive a returned string;
  - callers can supply multiple environments, implying repeated rendering with distinct bindings;
  - the unparser is generic over its host context because indentation, barrier, and spacing decisions are delegated outward.

## Dependencies
- `Ast_c.metavars_binding` for substitution environments.
- `Ast_c.info` for direct C token/info emission hooks.
- `Ast_cocci.anything` as the heterogeneous print input.

## Integration Points
- `unparse_c.ml` depends on `nlhint` and `pp_list_list_any` to translate SmPL replacement streams into token-level output.
- `unparse_hrule.ml` depends on the same API for final rule-body generation.
- The callback signature shows this module is designed as a reusable printer core rather than a standalone file emitter.

## Risks
- The exported callback contract is dense and order-sensitive; callers must provide coherent implementations for spacing, indentation, and barriers or formatting will degrade.
- `string ref` inside `SpaceOrNewline` exposes mutable shared state across module boundaries, which is powerful but easy to misuse.
- The interface does not describe semantic expectations for `generating`, `pos`, or barrier callbacks, so misuse is possible without reading the implementation.

## Test/Build Signals
- Compiler-enforced signature matching between `.ml` and `.mli` is the primary build signal.
- Integration tests should verify that both principal clients (`unparse_c.ml`, `unparse_hrule.ml`) satisfy the callback contract and interpret `nlhint` consistently.
