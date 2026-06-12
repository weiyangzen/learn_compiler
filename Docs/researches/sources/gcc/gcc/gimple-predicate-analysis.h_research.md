# Research: sources/gcc/gcc/gimple-predicate-analysis.h

## Purpose
This header defines the public data model and analysis interface for GCC’s simple predicate-analysis subsystem. It exposes the types used to represent normalized Boolean predicates and the `uninit_analysis` driver used to decide whether PHI uses are safely guarded.

## Important APIs/Data Structures
Main types:
- `pred_info`: one primitive Boolean test with `pred_lhs`, `pred_rhs`, `cond_code`, and `invert`,
- `pred_chain`: a conjunction (`AND`) of `pred_info`,
- `pred_chain_union`: a disjunction (`OR`) of `pred_chain`,
- `predicate`: owning wrapper around a disjunctive-normal-form-like representation plus an `m_cval` empty-value convention,
- `uninit_analysis`: analysis driver with memoized PHI-definition predicates and an embedded callback object `func_t`.

Important APIs:
- `predicate::init_from_control_deps`, `normalize`, `simplify`, `superset_of`, and dump/debug methods,
- `uninit_analysis::is_use_guarded`,
- `func_t::phi_arg_set`, allowing callers to define which PHI operands are “interesting”.

## Control Flow
The header describes a two-stage flow:
1. Build and transform predicate expressions through `predicate`.
2. Use those expressions inside `uninit_analysis` to compare use-side and def-side path conditions for PHIs.

`func_t` is the customization point. The default `phi_arg_set` marks all PHI arguments, while subclasses can narrow the search space.

## Dependencies
The types depend on GCC vector containers, `tree`, `gphi`, `basic_block`, `hash_set`, and bitmap-style reasoning, but the header avoids heavy implementation detail. The bit-mask macros at the end show that PHI operand tracking is intentionally limited to the width of `phi_arg_set_t`.

## Integration Points
This interface is designed for warning/analysis code that wants guarded-use reasoning without knowing predicate-construction internals. The callback object lets different clients define “interesting” operands while reusing the same CFG/predicate machinery.

## Risks
- `phi_arg_set_t` is a fixed-width bitset, so wide PHIs may be unsupported and collapse analysis precision.
- The `empty`/`true`/`false` encoding through `m_cval` and `m_preds.is_empty ()` is compact but subtle.
- Ownership is manual: `predicate` needs a destructor and copy assignment because chains allocate heap-backed vectors.

## Test/Build Signals
The interface itself signals intended usage through deleted copy operations on `uninit_analysis`, explicit destructor/copy assignment on `predicate`, and `constexpr max_phi_args`. Good validation should include empty/true/false predicate states, custom `func_t` filtering, and PHIs near the `max_phi_args` limit.
