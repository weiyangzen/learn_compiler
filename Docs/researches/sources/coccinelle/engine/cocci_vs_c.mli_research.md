# Research: sources/coccinelle/engine/cocci_vs_c.mli

## Purpose
This interface defines the public contract for the shared SmPL-versus-C comparison engine. It exposes the minimum surface needed for other matcher subsystems to instantiate the engine with their own state/effect model and then invoke rule-element matching against control-flow nodes.

## Important APIs and Data Structures
- `type mode = PatternMode | TransformMode`: distinguishes backtracking-oriented matching from transformation-oriented matching.
- `equal_metavarval` and `equal_inh_metavarval`: public equality helpers for `Ast_c.metavar_binding_kind`, separating ordinary binding comparison from inherited-binding comparison.
- `module type PARAM`: the core extension point. It requires:
  - A threaded state `tin` and result wrapper `'a tout`.
  - A generic `('a, 'b) matcher` type for comparing SmPL and C values.
  - Monadic combinators (`>>=`, `return`, `fail`) and choice/guard operators (`>||>`, `>|+|>`, `>&&>`, `mnot`).
  - Token tagging functions `tokenf` and `tokenf_mck`.
  - A large family of `distrf_*` callbacks that tag or distribute metavariable matches over expressions, types, arguments, declarations, fields, nodes, attributes, constants, fragments, and macro-related lists.
  - Nested matcher adaptors `cocciExp`, `cocciExpExp`, `cocciTy`, `cocciId`, and `cocciInit`.
  - Environment and constraint hooks: `envf`, `check_constraints`, `check_re_constraints`, `check_constraints_ne`, and `all_bound`.
  - Configuration flags for optional storage, qualifiers, value-format matching, optional declarer semicolons, optional attributes, and list/aggregate initialization compatibility.
- `module COCCI_VS_C`: the functor result. The interface intentionally exports only `type ('a, 'b) matcher` and `rule_elem_node`.

## Control Flow
The interface implies a two-stage control flow. First, a client implements `PARAM` to define how matching threads state, reports failure, stores bindings, and tags tokens. Second, the client instantiates `COCCI_VS_C` and calls `rule_elem_node` to compare an `Ast_cocci.rule_elem` against a `Control_flow_c.node`, receiving a result in the client-defined effect container.

Because the interface exports only `rule_elem_node`, all finer-grained recursive matchers remain encapsulated. This keeps the public API focused on statement/control-flow matching and prevents other modules from depending on internal matcher decomposition.

## Dependencies
- `Ast_cocci`, `Ast_c`, and `Control_flow_c` define nearly every public type flowing through the API.
- `Common.either` appears in many `distrf_*` signatures, so the interface expects callers to work with Coccinelle’s common sum-type wrappers.
- `Ast_ctl.modif` is not used here directly, which is consistent with this interface being about structural matching rather than CTL evaluation.

## Integration Points
- Pattern and transformation engines are the primary intended implementers of `PARAM`, as documented in the interface preamble.
- The `distrf_*` hooks show that this module integrates with token-distribution and range-tagging infrastructure, not just pure AST comparison.
- Constraint and environment callbacks make the interface the place where external metavariable policy is injected into the shared matcher.
- Exporting only `rule_elem_node` suggests downstream consumers integrate this engine at CFG-node granularity rather than by assembling lower-level matchers themselves.

## Risks
- `PARAM` is broad. Any implementation mismatch in one callback can produce subtle runtime failures even though the interface itself type-checks.
- The public API leaves much behavior implicit in callback semantics, especially around failure/backtracking, environment merging, and optional-feature flags.
- Since only `rule_elem_node` is exported, debugging mismatches may require inspecting the hidden implementation rather than using smaller public building blocks.

## Test/Build Signals
- The narrow export surface is a build signal that the maintainers expect this module to be consumed indirectly through higher-level matcher engines.
- The interface is stable enough to encode substantial dependency injection, which suggests downstream compilation will fail loudly if internal matching requirements change.
- No test hooks are declared here; validation likely comes from integration tests covering pattern matching and transformation end to end.
