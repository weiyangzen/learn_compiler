# Research: sources/gcc/gcc/go/gofrontend/wb.cc

## Purpose
`wb.cc` performs the Go frontend write-barrier pass. It prepares escape/address-taken state, propagates runtime no-write-barrier pragmas, and rewrites pointer-writing assignments into conditional write-barrier sequences required by the concurrent garbage collector.

## Important APIs/data structures
- `Mark_address_taken : Traverse` marks address-taken expressions, expands certain `append` assignments early, and rewrites non-escaping makeslice patterns into stack allocation.
- `Check_escape : Traverse` enforces runtime-package restrictions by rejecting heap-allocated locals/results and escaping closures.
- `Collect_writebarrierrec_functions` and `Collect_callees` drive pragma propagation over the local call graph.
- `Write_barriers : Traverse` is the main mutation pass over functions, blocks, variables, and statements.
- `Gogo` methods implement the barrier logic:
  `add_write_barriers`, `propagate_writebarrierrec`, `write_barrier_variable`, `assign_needs_write_barrier`, `is_nonwb_pointer`, `assign_with_write_barrier`, and `check_write_barrier`.
- `Statement_inserter`, `Expression`, `Statement`, `Node`, and `Runtime::make_call` are the key IR/editing primitives.

## Control flow
- `Gogo::add_write_barriers` exits on prior errors, runs `Mark_address_taken`, optionally propagates `//go:nowritebarrierrec` and checks runtime escape restrictions, then traverses the IR with `Write_barriers`.
- `Mark_address_taken`:
  expands `s = append(s, ...)` into flattened statements,
  marks array-slice address escapes,
  converts non-escaping allocations/heap expressions/slice literals to stack forms,
  and rewrites constant-size non-escaping `makeslice` into stack-allocated arrays plus slice headers.
- `propagate_writebarrierrec` seeds a worklist with top-level functions marked `GOPRAGMA_NOWRITEBARRIERREC`, traverses callees, skips already-marked and `YESWRITEBARRIERREC` functions, and upgrades reachable functions to `NOWRITEBARRIER`.
- `Write_barriers::statement` handles variable declarations and assignments:
  it tracks pointer variables known to point to non-barrier-managed storage,
  skips stack-only/non-pointer/ineligible cases,
  and replaces qualifying initialization/assignment statements with barrier-aware forms.
- `assign_with_write_barrier` evaluates/stabilizes LHS/RHS through temporaries, emits a plain assignment for the non-barrier path, then selects a specialized runtime call:
  `GCWRITEBARRIER` for pointer-shared kinds,
  split field handling for strings, interfaces, and slices,
  `TYPEDMEMMOVE` for general struct/array writes,
  or direct-interface unpacking for direct-iface values.
- `check_write_barrier` wraps the optimized write and barrier call in an `if` that loads `runtime.writeBarrier` as a synthetic `*uint32` and branches on whether barriers are disabled.

## Dependencies
- Includes diagnostics, operators, lexer support, `types.h`, `expressions.h`, `statements.h`, `runtime.h`, and `gogo.h`.
- Depends on prior escape-analysis results through `Node::make_node(...)->encoding()`.
- Uses type predicates from `Type` heavily to decide pointer containment, heap eligibility, and specialized lowering paths.
- Depends on runtime entry points like `GCWRITEBARRIER` and `TYPEDMEMMOVE`.

## Integration points
- Runs after escape analysis and before final lowering/code generation.
- Mutates frontend IR in place, so later passes see explicit temporaries, rewritten assignments, and conditional runtime calls.
- Runtime-package compilation gets additional enforcement through pragma propagation and `Check_escape`.
- `unsafe`-style pointer conversions and interface/slice/string layout helpers are used directly when forming runtime calls.

## Risks
- This pass is semantic and lowering-sensitive at once; an incorrect skip or over-application can produce latent GC unsafety rather than immediate compile failures.
- It assumes runtime layout details for strings, interfaces, slices, and `runtime.writeBarrier`; those must stay synchronized with libgo/runtime.
- The non-write-barrier pointer tracking is block-local and heuristic, so bugs here can misclassify writes around control-flow or conversion-heavy code.
- It rewrites statements while traversing and tracks injected statements manually, which is a classic source of missed visits or double-processing if invariants change.

## Test/build signals
- Correctness signals include successful runtime-package builds without forbidden escapes and successful compilation of programs using maps, interfaces, slices, strings, and heap-allocated pointer-bearing structs.
- The pass has explicit diagnostics for prohibited runtime escapes and write barriers under `NOWRITEBARRIER`, so regression tests likely fail with frontend errors if those invariants are broken.
- Because it depends on escape analysis and runtime call contracts, integration tests and libgo/runtime builds are stronger signals than isolated compilation alone.
