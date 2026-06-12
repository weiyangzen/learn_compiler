# Chunk Research: chunk_9719b533f1d5_0002

Source path: `sources/rust/compiler/rustc_trait_selection/src/error_reporting/traits/suggestions.rs`
Line range: 5808-6637

## Scope

This chunk is the final slice of `suggestions.rs`. It begins inside
`TypeErrCtxt::suggest_add_result_as_return_type`, closes the inherent
`impl TypeErrCtxt` block, and then defines helper visitors, type folders, and
free diagnostic-suggestion functions used by earlier parts of the file and by
`fulfillment_errors.rs`.

The code is diagnostic infrastructure for trait-selection and obligation
errors. It does not implement trait solving itself; it inspects obligation
causes, HIR nodes, type predicates, spans, and typeck results to produce
compiler notes, labels, and suggestions with appropriate applicability.

## APIs And Helpers

- `TypeErrCtxt::suggest_add_result_as_return_type` suggests changing a local
  function or inherent method using `?` from implicit unit return to
  `Result<(), Box<dyn std::error::Error>>`, and may add `Ok(())` at the end of
  an empty-tail block.
- `TypeErrCtxt::suggest_unsized_bound_if_applicable` handles failed implicit
  `Sized` obligations from where-clause contexts. It either delegates to an
  ADT-specific indirection hint or suggests adding `?Sized` to a generic
  parameter bound.
- `TypeErrCtxt::suggest_indirection_for_unsized` is a private helper for the
  previous method. It uses `FindTypeParam` to find bare `T` field uses in an
  ADT and emits span help explaining that `T: ?Sized` would need indirection.
- `TypeErrCtxt::suggest_swapping_lhs_and_rhs` suggests swapping equality
  operands when the reverse `PartialEq` implementation exists.
- `hint_missing_borrow` compares function pointer argument reference depth and
  emits subdiagnostics to add or remove borrows in a signature.
- `SelfVisitor` collects `Self::Assoc` type-relative HIR paths, optionally
  restricted to one associated item name.
- `ReturnsVisitor` collects expressions that participate in a function return
  path, including explicit `return`, block tail expressions, `if` branches, and
  match arm bodies.
- `AwaitsVisitor` collects awaited expression `HirId`s from lowered await
  yields.
- `NextTypeParamName` and its slice implementation pick an unused type
  parameter name, preferring the capitalized first character of a proposed
  name and then common single-letter fallbacks.
- `ReplaceImplTraitVisitor` records HIR type spans referring to a specific
  synthetic generic parameter, used for replacing `impl Trait` with an explicit
  type parameter in suggestions.
- `get_explanation_based_on_obligation` builds the main text for trait
  obligation failures, including special wording for `main`, fn items,
  closures, unstable traits, and negative trait predicates.
- `ReplaceImplTraitFolder` rewrites one `ty::Param` by index to a replacement
  `Ty`, preserving all other type structure via `super_fold_with`.
- `suggest_desugaring_async_fn_to_impl_future_in_trait` creates a multipart
  suggestion that desugars an async trait method signature to an explicit
  `impl std::future::Future<Output = ...>` return and wraps provided bodies in
  `async { ... }`.
- `point_at_assoc_type_restriction` diagnoses `Self::Assoc` restrictions in
  `impl` where clauses during impl evaluation cycles, suggesting deletion of
  illegal bounds and, when possible, replacement with the associated type
  specified by the current impl.
- `get_deref_type_and_refs` strips nested reference types and returns the
  terminal type plus reference mutability chain.
- `FindTypeParam` is a HIR visitor that records bare uses of a named type
  parameter in ADTs while ignoring references, raw pointers, trait objects, and
  where clauses.
- `ParamFinder` is a type visitor that collects `ty::Param` names from a
  predicate and checks whether those params are available in a HIR generics
  list for bound suggestions.

## Control Flow

`suggest_add_result_as_return_type` is gated tightly. It returns unless the
obligation cause, after peeling derives, is `QuestionMark`; the trait is the
`FromResidual` diagnostic item; the first trait-ref type argument is `()`; and
the second is the `Result` diagnostic ADT. It also restricts edits to local
free functions and inherent methods by looking up `obligation.cause.body_id`
in HIR and rejecting foreign functions, trait methods, and trait impl methods.
When all gates pass, it builds a multipart suggestion: insert an explicit
`Result<(), Box<dyn std::error::Error>>` return type and, for a block with no
tail expression, insert an indented `Ok(())` before the closing brace.

`suggest_unsized_bound_if_applicable` starts from a trait predicate obligation,
then accepts only `WhereClause` or `WhereClauseInExpr` causes with a real span.
It requires a local HIR node, a `Sized` lang item obligation, visible generics,
and a generic parameter whose span matches the cause span. Explicit `Sized`
bounds suppress the suggestion. For ADTs, it first attempts
`suggest_indirection_for_unsized`; otherwise it computes the correct insertion
span using `bounds_span_for_suggestions`, optionally parenthesizing existing
bounds, and emits a machine-applicable `?Sized` suggestion.

`suggest_indirection_for_unsized` visits the ADT and exits with `false` when
there are no bare type-parameter uses. If there are invalid spans, it creates a
`MultiSpan` with a label on the generic parameter and labels on each bare field
use, then emits help rather than a direct code replacement.

`suggest_swapping_lhs_and_rhs` only runs for `ObligationCauseCode::BinOp`.
It requires current `typeck_results`, HIR expressions for both sides, known
expression types, and a trait predicate for `PartialEq`. It queries the
inference context to check whether `rhs_ty: PartialEq<lhs_ty>` must apply in
the current `ParamEnv`. If so, it obtains source snippets for both operands and
emits a multipart replacement swapping their spans.

The visitor types are mostly straightforward HIR or type-tree walks. Notable
control-flow details:

- `ReturnsVisitor` uses an `in_block_tail` state flag. Body traversal starts in
  tail mode, walks statements with tail mode disabled, and recursively follows
  only tail-position block, `if`, and `match` result paths while still finding
  explicit `return` expressions elsewhere.
- `AwaitsVisitor` recognizes lowered await expressions through
  `ExprKind::Yield(_, YieldSource::Await { expr: Some(id) })`.
- `SelfVisitor` recognizes `<Self>::Assoc`-style HIR via
  `QPath::TypeRelative` whose inner path resolves to `Res::SelfTyAlias`.
- `ReplaceImplTraitVisitor` does not keep walking a matched type path after
  recording it, avoiding duplicate nested records for that HIR type node.
- `FindTypeParam` records only non-nested bare path uses matching the target
  symbol. It temporarily sets `nested = true` while walking arbitrary path
  types so generic arguments like `Box<T>` are not treated the same as a direct
  field `T`.

`point_at_assoc_type_restriction` has the densest local control flow. It first
requires a projection predicate, recovers the associated item name either from
RPITIT metadata or the item name, then iterates generic predicates with a
peekable iterator and tracks the previous bound. For a matching bound span, it
computes the smallest deletion span that should leave valid syntax: the whole
where clause if this is the only where-bound, through the next predicate if a
following comma can be consumed, from the previous comma for a final bound, to
the where-clause end for another where-bound fallback, or just the current
span. It then either labels the associated type in the impl and suggests
replacing `Self::Assoc` paths with `tcx.type_of(new.def_id).skip_binder()`, or
emits a note over all collected `Self` associated-type paths.

## State And Data Effects

The chunk mutates no compiler semantic state. Its effects are confined to
diagnostic builders and local visitor accumulators:

- `Diag` values receive multipart suggestions, verbose suggestions,
  subdiagnostics, notes, labels, and help messages.
- `SelfVisitor.paths`, `ReturnsVisitor.returns`, `AwaitsVisitor.awaits`,
  `ReplaceImplTraitVisitor.ty_spans`, `FindTypeParam.invalid_spans`, and
  `ParamFinder.params` are local collection state used to prepare diagnostics.
- `ReturnsVisitor.in_block_tail` and `FindTypeParam.nested` are traversal state
  flags that shape what gets collected.
- Suggestions carry explicit `Applicability` values. The `?Sized` bound
  insertion is `MachineApplicable`, several syntax-sensitive or semantic
  rewrites are `MaybeIncorrect`, and replacement of known associated type paths
  is `MachineApplicable`.
- The code reads type-system and HIR state through `TyCtxt`, `InferCtxt`,
  `TypeckResults`, obligation causes, lang/diagnostic item tables, source-map
  snippets, spans, generics, associated-items tables, stability metadata, and
  RPITIT metadata.

## Dependencies

- Core compiler context: `TyCtxt`, `InferCtxt`, `ParamEnv`, `TypeckResults`,
  `PredicateObligation`, `ObligationCauseCode`, `ImplDerivedCause`, and
  `ty::{PredicateKind, ClauseKind, PolyTraitPredicate, Ty, TypeFolder,
  TypeVisitor}`.
- HIR data and visitors: `hir::Node`, `ItemKind`, `ImplItemKind`,
  `Generics`, `GenericParam`, `WherePredicateKind`, `TraitFn`, `FnSig`,
  `QPath`, `TyKind`, `ExprKind`, `YieldSource`, `Visitor`, and
  `intravisit::walk_*` helpers.
- Diagnostic infrastructure: `Diag`, `MultiSpan`, `Applicability`,
  `EmissionGuarantee`, and local `errors::AdjustSignatureBorrow`.
- Lang and diagnostic items: `LangItem::Sized`, `LangItem::PartialEq`,
  `sym::FromResidual`, `sym::Result`, and `std::future::Future` text emitted
  by the async-trait desugaring suggestion.
- Source text utilities: `source_map().end_point`, `indentation_before`,
  `span_extend_while_whitespace`, and `span_to_snippet`.
- Earlier chunks of the same file call many of these helpers:
  `suggest_restriction` uses `NextTypeParamName`, `ReplaceImplTraitFolder`,
  `ReplaceImplTraitVisitor`, and `ParamFinder`;
  coroutine diagnostics use `AwaitsVisitor`;
  output-conversion diagnostics use `ReturnsVisitor`;
  function-pointer mismatch diagnostics use `hint_missing_borrow` and
  `get_deref_type_and_refs`;
  associated-type restriction diagnostics call
  `point_at_assoc_type_restriction`;
  async-fn-in-trait diagnostics call
  `suggest_desugaring_async_fn_to_impl_future_in_trait`.
- `fulfillment_errors.rs` imports or invokes this chunk's
  `get_explanation_based_on_obligation`, `suggest_add_result_as_return_type`,
  `suggest_swapping_lhs_and_rhs`, and `suggest_unsized_bound_if_applicable`.

## Risks And Invariants

- Span precision is critical. Many suggestions remove or insert syntax around
  generics and where clauses; an off-by-one span can produce invalid code or
  delete neighboring predicates.
- `suggest_add_result_as_return_type` intentionally limits edits to local free
  functions and inherent methods. Applying the same rewrite to trait methods,
  trait impl methods, or foreign functions would be semantically wrong or
  unavailable because the body/signature contract may be external.
- The `?Sized` suggestion must not be emitted when an explicit `Sized` bound is
  present; doing so would conflict with user-written bounds. For ADTs, bare
  type-parameter fields remain invalid under `T: ?Sized`, so the code emits
  indirection help instead of a direct bound rewrite when needed.
- `FindTypeParam` deliberately treats nested path uses such as `Box<T>` as not
  direct bare uses. The comments acknowledge that this may still create later
  obligations, but those follow-up errors are considered acceptable for the
  diagnostic flow.
- `suggest_swapping_lhs_and_rhs` depends on successful source snippets. Macro
  expansion, generated code, or complex spans may suppress the suggestion even
  when the type relation is true.
- `hint_missing_borrow` assumes `found` and `expected` have already been
  converted to `FnPtr`; otherwise it calls `span_bug!`. Its callers must uphold
  that precondition.
- `ReturnsVisitor`'s tail-position model is diagnostic-oriented, not a full
  MIR control-flow analysis. Divergence, loops, closures, and desugared forms
  outside the HIR patterns visible here may require care in callers.
- `get_explanation_based_on_obligation` includes stability-sensitive wording.
  It suppresses unstable-trait wording when
  `-Zforce-unstable-if-unmarked` is enabled to avoid noisy diagnostics.
- `suggest_desugaring_async_fn_to_impl_future_in_trait` assumes async trait
  method lowering produces an opaque type with one `Future<Output = ...>`
  bound. It returns `None` instead of ICEing if that invariant is not visible.
- `point_at_assoc_type_restriction` relies on HIR predicate ordering and origin
  to compute deletion spans. Mixed inline bounds and where-clause predicates
  are handled, but syntax shape changes in HIR lowering could affect the
  deletion heuristics.
- `ParamFinder::can_suggest_bound` returns true if any collected parameter is
  available in the item's generics, despite its comment saying all parameters
  can be referenced. That may be intentional because `Self` is also accepted,
  but it is a visible risk area for over-eager bound suggestions involving
  multiple unavailable params.

## Unresolved Cross-Chunk References

- The start of `suggest_add_result_as_return_type`, the surrounding
  `TypeErrCtxt` impl, and the preceding `ty_kind_suggestion` helper begin
  before line 5808.
- The main call sites and diagnostic sequencing live outside this chunk,
  especially in `fulfillment_errors.rs` and earlier methods in this file.
  This chunk shows how suggestions are built, not exactly when every suggestion
  is selected relative to competing diagnostics.
- `errors::AdjustSignatureBorrow` is referenced but defined elsewhere, so the
  exact rendered text for borrow adjustment subdiagnostics is external.
- The precise contracts for `Generics::bounds_span_for_suggestions`,
  `tail_span_for_predicate_suggestion`, `add_where_or_trailing_comma`,
  `Node::fn_decl`, `expect_opaque_ty`, and source-map helpers are outside this
  range.
- The HIR lowering invariants for async fn in traits, RPITIT metadata, await
  desugaring, and `Self` associated-type paths are assumed from other compiler
  components.
- There is no following chunk for this source file content: line 6637 is the
  file end in the inspected workspace.
