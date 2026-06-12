# Research: sources/gcc/gcc/cfgexpand.h

## Purpose

`cfgexpand.h` is the narrow public interface for GCC's tree-to-RTL lowering pass implemented in `cfgexpand.cc`. Rather than exposing the pass internals, it publishes a small set of entry points that other parts of GCC can call when they need reconstructed tree expressions from GIMPLE assignments, stack-frame estimation, CFG edge removal during expansion, or consistent RTL binding for parameters/results.

## Important APIs/Data Structures

- `tree gimple_assign_rhs_to_tree(gimple *)`: converts a `GIMPLE_ASSIGN` RHS back into a tree expression. Callers can use this when they need a tree-form view of a lowered assignment, including debug-oriented reconstruction paths.
- `HOST_WIDE_INT estimated_stack_frame_size(struct cgraph_node *)`: returns a coarse stack-frame estimate for a function represented by a call-graph node. The return type signals that the result is an integer heuristic value meant for higher-level policy decisions.
- `void expand_remove_edge(edge)`: expansion-safe edge deletion helper. Its presence in the header indicates that CFG updates during lowering are expected to route through this wrapper rather than calling raw `remove_edge` in all contexts.
- `void set_parm_rtl(tree, rtx)`: binds a parameter or result declaration to its RTL location while keeping the default SSA definition synchronized.

The header defines no new structs or classes. Its role is API publication, not type ownership; all substantive state such as `ssaexpand`, stack-packing records, and pass classes remain private to the implementation file.

## Control Flow

The header itself contains no executable control flow. Its control-flow relevance comes from how callers cross the tree/RTL boundary:

1. IPA or call-graph logic can query `estimated_stack_frame_size` before full RTL expansion.
2. Expansion-time code can remove CFG edges through `expand_remove_edge` when the function may be in a mixed GIMPLE/RTL state.
3. Parameter/result setup code can call `set_parm_rtl` to keep declaration RTL and SSA default definitions aligned.
4. Debug or lowering helpers can call `gimple_assign_rhs_to_tree` to reify assignment RHS trees.

This makes the header the formal seam between `cfgexpand.cc` internals and selected external consumers.

## Dependencies

The header deliberately keeps dependencies minimal. It relies on forward-visible GCC core types rather than including large implementation headers directly:

- `tree` from GCC's tree IR.
- `gimple` from GIMPLE IR.
- `HOST_WIDE_INT` for machine-sized integer reporting.
- `struct cgraph_node` for call-graph based stack estimation.
- `edge` for CFG manipulation.
- `rtx` for RTL object binding.

That small surface helps reduce recompilation fanout while still advertising the key cross-module hooks.

## Integration Points

- `cfgexpand.cc` is the implementation partner for every declaration in this header.
- Middle-end IPA or inlining heuristics integrate through `estimated_stack_frame_size`.
- Tree/CFG lowering code integrates through `expand_remove_edge`.
- Function prologue/argument expansion logic integrates through `set_parm_rtl`.
- Debug-expression or statement-reconstruction paths integrate through `gimple_assign_rhs_to_tree`.

Because the header exports only these four declarations, it also communicates an architectural constraint: most expansion behavior is intentionally private and should not be coupled to directly from other modules.

## Risks

- The header provides only raw function declarations, so callers must already respect the implementation's hidden preconditions. For example, `set_parm_rtl` only makes sense for `PARM_DECL` or `RESULT_DECL`, and `expand_remove_edge` is intended for expansion-time CFG states rather than arbitrary later RTL cleanup.
- Since no ownership or lifetime rules are documented here, misuse has to be caught by implementation assertions rather than the type system.
- The minimal header avoids exposing internal data structures, which is good for encapsulation, but it also means external users need source-level knowledge of `cfgexpand.cc` behavior to use these entry points safely.

## Test/Build Signals

- The include guard `GCC_CFGEXPAND_H` is the primary build-level signal that the interface is intended for repeated inclusion across translation units.
- The small exported surface is a maintenance signal: if external code starts needing more than these declarations, that is evidence of growing coupling to expansion internals.
- Because the declarations correspond to assertion-heavy implementations in `cfgexpand.cc`, successful use in checking builds is an indirect validation signal for callers.
