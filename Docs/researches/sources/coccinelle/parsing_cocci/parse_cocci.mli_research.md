# Research: sources/coccinelle/parsing_cocci/parse_cocci.mli

## Purpose
`parse_cocci.mli` declares the public API for parsing Coccinelle semantic patch files. It exposes the low-level `parse` result and the higher-level `process` pipeline that returns fully analyzed rules plus auxiliary metadata used by later tooling.

## Important APIs/data structures
- `exception Bad_virt of string` signals unknown or invalid virtual-rule references.
- `exception SMPLParseError of string` is the normalized parse/semantic error surfaced to callers.
- `parse` returns iso file references, parsed `Ast0_cocci.parsed_rule` values, declared virtual rules, and accumulated metavariables.
- `process` returns:
  parsed metavariables by rule,
  final `Ast_cocci.rule` list,
  script rules for compilation,
  free-variable and negated-position metadata,
  used-after/fresh-position summaries,
  search/build signals from `Get_constants2`,
  booleans for parsed string constants and presence of modifications.

## Control flow
- The interface exposes a two-stage parsing model:
  `parse` for source-to-`Ast0` parsing and `process` for source-to-semantic-rule processing with analyses.
- The large tuple returned by `process` shows it is not just a parser but also an orchestration entry point for later passes.

## Dependencies
- Public types mention `Common.either`, `Ast0_cocci.parsed_rule`, `Ast_cocci.rule`, `Ast_cocci.metavar`, `Ast_cocci.meta_name`, `Str.regexp`, and `Get_constants2.combine`.

## Integration points
- Downstream compiler/execution code can depend on `process` as the single front door for loading semantic patches.
- The interface ties parser output directly to free-variable analysis and search-token generation, so callers do not need to invoke those passes manually.

## Risks
- The `process` return type is dense and positional, so callers are vulnerable to misuse if tuple components are unpacked inconsistently.
- Any change to the tuple shape is a wide-breaking API change because the interface is explicit and high-arity.
- Error reporting is stringly typed via exceptions rather than richer structured diagnostics.

## Test/build signals
- OCaml typechecking gives strong compatibility checks for consumers of this interface.
- End-to-end parse tests are necessary because most correctness properties are encoded in the meaning of returned tuple components rather than in narrower abstract types.
