# Research: sources/gcc/gcc/value-query.h

## Purpose
`value-query.h` declares the abstract query interface used by GCC optimization passes to ask for either singleton values or general value ranges. It is the contract layer between passes and the concrete ranger/global-range implementations.

## Important APIs/Data Structures
- `class range_query`: the main abstract interface.
- `virtual bool range_of_expr(vrange &, tree, gimple *) = 0`: the only mandatory override for a range-aware implementation.
- Default virtual hooks:
  - `range_on_edge`
  - `range_of_stmt`
  - `range_on_entry`
  - `range_on_exit`
  - `value_of_expr`
  - `value_on_edge`
  - `value_of_stmt`
  - `value_on_entry`
  - `value_on_exit`
- Update hooks:
  - `update_range_info(tree)`
  - `update_range_info(tree, const vrange &)`
- Oracle accessors and lifecycle controls:
  - `relation()/create_relation_oracle()/destroy_relation_oracle()`
  - `infer_oracle()/create_infer_oracle()/destroy_infer_oracle()`
  - `gori()/gori_ssa()/create_gori()/destroy_gori()`
- `class global_range_query : public range_query`: the default global implementation backed by `SSA_NAME_RANGE_INFO`.
- Global helpers:
  - `get_global_range_query()`
  - `get_range_query(const function *)`
  - `gimple_range_global(vrange &, tree, function *)`

## Control Flow
- The intended control flow is "derived class implements `range_of_expr`; base class supplies the rest."
- Default `value_*` calls route through `range_*`, then return a `tree` only for singleton results.
- Default edge/statement/basic-block range queries also route back to `range_of_expr`, which makes the interface safe but globally biased until a pass overrides the context-specific methods.
- `get_range_query` chooses the function-local active query object when present and otherwise falls back to the global singleton `global_ranges`.

## Dependencies
- Includes `value-relation.h`, so the interface is coupled to relation, inference, and GORI oracle types declared in the wider range-analysis subsystem.
- Uses GCC IL types such as `tree`, `gimple`, `edge`, `basic_block`, and `function`.
- Depends on `vrange` as the polymorphic range carrier.

## Integration Points
- Any pass doing range-aware simplification, VRP-style reasoning, or CFG-sensitive folding can depend only on this header and remain agnostic about the specific range engine underneath.
- The header explicitly preserves compatibility with older `vr-values` style users via `get_value_range`-style behavior noted in comments, even though the modern path is `range_*`.
- Function-local state is wired through `function::x_range_query`, making this interface the handoff point between generic passes and pass-specific query implementations.

## Risks
- The interface defaults are intentionally global and may be too weak for passes that actually need edge- or statement-specific precision; users can get correct but imprecise results if they call the wrong entry point.
- The ownership model for relation/infer/GORI oracles is partly internal (`share_query`, `m_shared_copy_p` in the implementation), so embedders must follow the existing lifecycle rather than improvising.
- The header exposes several analysis subsystems through one object, which is convenient but creates broad coupling between passes and the ranger infrastructure.

## Test/Build Signals
- No tests live in the header.
- Interface stability is guarded mostly by C++ virtual dispatch and by implementation-side assertions in [`value-query.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/value-query.cc).
- Consumers also inherit validation from `vrange::verify_range` and relation-oracle checking when assertions are enabled.
