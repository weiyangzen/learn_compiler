# Chunk Research: chunk_b9a08c06d907_0001

Source: `sources/rust/compiler/rustc_trait_selection/src/error_reporting/traits/suggestions.rs`
Line range: 1-5807

## Scope

This chunk contains the imports, early local helper types, the free `suggest_restriction` helper, most of the `impl TypeErrCtxt<'a, 'tcx>` diagnostic suggestion methods, and the opening signature of `suggest_add_result_as_return_type`. It is trait-selection error-reporting code: it inspects obligation causes, HIR nodes, inferred types, candidate impls, coroutine metadata, and source spans to attach targeted notes and fix suggestions to `Diag`.

The chunk ends mid-item at the start of:

```rust
pub(super) fn suggest_add_result_as_return_type(
    &self,
    obligation: &PredicateObligation<'tcx>,
    err: &mut Diag<'_>,
    trait_pred: ty::PolyTraitPredicate<'tcx>,
```

The function body and closing of the `impl` are outside this chunk.

## APIs And Data Types

- `CoroutineInteriorOrUpvar`: public enum used to distinguish whether an async/coroutine trait failure is caused by an interior value live across an await/yield or by a captured upvar.
- `CoroutineData<'a, 'tcx>`: private wrapper around `TypeckResults` with methods to recover upvar spans and awaited-expression spans matching a target type.
- `predicate_constraint`: formats a where-clause insertion span and text for a predicate.
- `suggest_restriction`: free public helper that suggests adding trait bounds to generic params, supertraits, or desugaring argument-position `impl Trait` into a named type parameter when associated type restrictions are needed.
- `PeeledRef<'tcx>`: internal record for one removable leading reference layer from an expression, preserving the removal span and resulting type.
- `impl TypeErrCtxt<'a, 'tcx>`: this chunk defines many diagnostic helpers, mostly `pub(super)` methods called by trait error reporting.

Important methods in this chunk include:

- Field and autoderef diagnostics: `note_field_shadowed_by_private_candidate_in_cause`, `note_field_shadowed_by_private_candidate`.
- Bound suggestions: `suggest_restricting_param_bound`, `suggest_impl_trait`, `suggest_desugaring_async_fn_in_trait`.
- Borrow/deref/call suggestions: `suggest_dereferences`, `suggest_fn_call`, `suggest_add_reference_to_arg`, `suggest_borrowing_for_object_cast`, `peel_expr_refs`, `suggest_remove_reference`, `suggest_remove_ref_from_param`, `suggest_remove_await`, `suggest_change_mut`.
- Function and closure diagnostics: `extract_callable_info`, `report_closure_arg_mismatch`, `note_conflicting_fn_args`, `note_conflicting_closure_bounds`.
- Obligation explanation: `maybe_note_obligation_cause_for_async_await`, `note_obligation_cause_for_async_await`, `note_obligation_cause_code`.
- User-code fixups: `check_for_binding_assigned_block_without_tail_expression`, `suggest_add_clone_to_arg`, `suggest_semicolon_removal`, `suggest_borrow_for_unsized_closure_return`, `suggest_cast_to_fn_pointer`, `suggest_await_before_try`, `suggest_floating_point_literal`, `suggest_derive`, `suggest_dereferencing_index`, `suggest_convert_to_slice`, `suggest_tuple_wrapping`, `suggest_shadowed_inherent_method`, `explain_hrtb_projection`, `ty_kind_suggestion`.
- Method-chain analysis: `note_function_argument_obligation`, `suggest_option_method_if_applicable`, `look_for_iterator_item_mistakes`, `point_at_chain`, `probe_assoc_types_at_expr`.

## Control Flow

The file is organized as a diagnostic toolbox rather than one linear algorithm. Most methods follow this pattern:

1. Match a narrow `ObligationCauseCode`, predicate shape, HIR node, or type kind.
2. Recover source spans and typeck data from `TyCtxt`, `TypeckResults`, and the current `InferCtxt`.
3. Construct hypothetical obligations with a modified self type, argument type, borrow, deref, associated type projection, or return type.
4. Use solver probes such as `predicate_may_hold`, `predicate_must_hold_modulo_regions`, `type_implements_trait`, `evaluate_obligation_no_overflow`, or `can_eq` to avoid emitting suggestions that obviously do not type-check.
5. Emit `span_suggestion`, `multipart_suggestion`, `span_note`, `span_label`, or `help`.

`suggest_restricting_param_bound` walks upward from a body owner through parent HIR nodes until it finds a generics-bearing item where a missing bound can be suggested. It distinguishes direct type parameter self types, associated type projections, `Self` in trait contexts, and arbitrary bounds that mention params available on the current item.

`suggest_dereferences`, `suggest_add_reference_to_arg`, `suggest_remove_reference`, and `suggest_change_mut` are symmetric repair routines. They inspect argument or binary-operator contexts, try altered reference forms, handle parentheses and method receivers, and suppress suggestions in macros or nonsensical trait cases like `Copy`, `Clone`, `Unpin`, `Sized`, and `Send` borrow suggestions.

`suggest_fn_call` uses `extract_callable_info` to determine whether the failed self type is callable. If calling it would make the output satisfy the failed trait bound, it suggests `(...)`, special-cases async zero-arg closures into async blocks, and labels local callable definitions when the call site cannot be edited directly.

`maybe_note_obligation_cause_for_async_await` climbs the obligation-cause chain to locate inner and outer coroutine obligations. It then resolves coroutine typeck data, awaits, MIR coroutine witness fields, or upvars to find the value causing an auto-trait failure. `note_obligation_cause_for_async_await` rewrites `Send`/`Sync` future/coroutine messages and adds await/yield or capture notes before delegating back to `note_obligation_cause_code` for the original bound source.

`note_obligation_cause_code` is the central recursive explanation routine. It pattern-matches many `ObligationCauseCode` variants, emits specialized notes for sizedness, where clauses, const generics, sealed traits, impl-derived requirements, host-effect obligations, function arguments, opaque return types, type aliases, and comparison errors, then recursively follows parent causes with `ensure_sufficient_stack`.

`note_function_argument_obligation` is called from `note_obligation_cause_code` for function-argument failures. It can suggest removing unnecessary method calls, detect blocks that were likely intended as closures, compute type diffs between instantiated where predicates and failed predicates, annotate method chains through `point_at_chain`, label the call introducing the bound, and check for `Option::as_deref`/`as_deref_mut` opportunities.

`point_at_chain` walks receiver chains from right to left, probing associated type projections at each method call. It records where associated types such as `Iterator::Item` changed, labels root expression types, and calls `look_for_iterator_item_mistakes` for iterator-specific repairs.

## State And Invariants

- Most routines rely on `self.typeck_results`; they return early if diagnostics are being emitted outside type checking.
- Spans are treated carefully. Code checks `can_be_used_for_suggestions`, `from_expansion`, `in_external_macro`, desugaring contexts, snippet availability, and ancestor relationships before producing machine-applicable edits.
- Obligation chains can be deep or recursive, so recursive cause explanation uses `ensure_sufficient_stack`, `obligated_types`, and `seen_requirements` to reduce overflow and redundant notes.
- Suggestions are gated by trait solving probes. The code generally does not emit a fix unless the transformed obligation may or must hold.
- Inference variables and escaping bound vars are handled conservatively. Some paths instantiate bound regions with erased regions or fresh vars, while others bail out if non-region inference remains.
- Diagnostics sometimes mutate existing errors, notably async `Send`/`Sync` failures and borrow suggestions with custom messages.
- `ty_kind_suggestion` generates placeholder values for types, preferring concrete literals, empty collections, `Default::default()`, recursive `Box`, `Option`, `Result`, refs, arrays, and tuples where possible.

## Dependencies

This chunk depends heavily on rustc internals:

- `rustc_errors`: `Diag`, `EmissionGuarantee`, `MultiSpan`, `Applicability`, diagnostic codes and styles.
- `rustc_hir`: HIR nodes, expressions, patterns, generics, coroutine metadata, visitors, lang items, desugaring/source forms.
- `rustc_infer`: `InferCtxt`, normalization, fresh var instantiation, binder handling.
- `rustc_middle::ty`: type constructors, predicates, trait refs, projections, ADTs, closures, coroutines, dynamic types, type visitors/folders, print helpers.
- `rustc_span`: spans, symbols, identifiers, macro/desugaring context.
- Local trait-selection and error-reporting modules: `TypeErrCtxt`, `Obligation`, `PredicateObligation`, `ObligationCauseCode`, `ImplCandidate`, `SelectionContext`, `ObligationCtxt`, and helper visitors such as `FindExprBySpan`.

The chunk calls helper APIs that are defined later in the same file, beyond this line range:

- `ReturnsVisitor`, used by `suggest_impl_trait`.
- `AwaitsVisitor`, used by `CoroutineData::get_from_await_ty` and async/coroutine notes.
- `NextTypeParamName`, `ReplaceImplTraitVisitor`, and `ReplaceImplTraitFolder`, used by `suggest_restriction`.
- `hint_missing_borrow`, used by `report_closure_arg_mismatch`.
- `get_deref_type_and_refs`, used by closure/function argument mismatch logic.
- `suggest_desugaring_async_fn_to_impl_future_in_trait`, used by `suggest_desugaring_async_fn_in_trait`.
- `point_at_assoc_type_restriction`, used inside `note_obligation_cause_code` for impl-derived projection restrictions.
- `ParamFinder`, used by `suggest_restricting_param_bound`.

## Risks And Edge Cases

- Many suggestions depend on exact source spans. Macro expansions, HIR desugarings, empty spans, and whitespace-sensitive edits are recurring risk points.
- Some suggestions are intentionally `MaybeIncorrect` or `HasPlaceholders` because trait solving can show plausibility but not user intent.
- Async/coroutine diagnostics mix HIR typeck results with MIR coroutine witness data. The code avoids cycles by querying typeck only when the coroutine is not the in-progress owner, and it suppresses detailed internals for non-local coroutines.
- Recursive obligation chains can duplicate notes or overflow without the existing stack and seen-set guards.
- Sealed-trait messaging relies on visibility and visible-parent checks; foreign or non-ADT cases are necessarily approximate.
- Associated type chain diagnostics use heuristic probing and can miss or overgeneralize iterator-chain causes, as noted by FIXME comments around `Iterator::collect` and map semicolon handling.
- Borrow/deref suggestions must preserve semantics around mutability, method receivers, `Box` moves, `Copy`, and nested refs. Several comments note missed mixed deref/remove-reference cases.
- `suggest_restriction` avoids unstable or return-type-notation-sensitive projections and expanded where-clause spans, which can suppress otherwise useful suggestions.
- `suggest_impl_trait` clears diagnostic children and rewrites E0746-style messages; this is high impact and must be kept aligned with primary diagnostic construction elsewhere.

## Unresolved Cross-Chunk References

- The body of `suggest_add_result_as_return_type` starts after line 5807 and must be researched in the next chunk before documenting its behavior.
- Several helper definitions used in this chunk are outside the requested range, especially visitor/folder helpers and associated-type restriction helpers listed above. Their precise implementation details are unresolved here.
- Calls into sibling modules and rustc query APIs, such as `FindExprBySpan`, `suggest_constraining_type_param`, `suggest_arbitrary_trait_bound`, `find_similar_impl_candidates`, `autoderef_steps`, and `is_recursive_obligation`, are not defined in this chunk and should be treated as external behavior.
- The call graph into this file from the surrounding trait error reporter is not visible in this chunk, so the exact sequencing among these suggestion methods is determined elsewhere.
