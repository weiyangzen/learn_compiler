# Research: sources/gcc/gcc/gimple-array-bounds.h

## Purpose
This header declares the `array_bounds_checker` helper used by GCC's GIMPLE array-bounds warning pass. It exposes the minimal class interface needed by the implementation while encapsulating the current-function context, pointer/range query state, and per-statement traversal callbacks.

## Important APIs/Data Structures
- `class array_bounds_checker`
  - Public API: constructor `array_bounds_checker(function *)` and `check()`.
  - Private analysis hooks: `check_array_bounds`, `check_array_ref`, `check_mem_ref`, `check_addr_expr`, `get_value_range`.
  - State:
    - `function *fun`: current function under analysis.
    - `pointer_query m_ptr_qry`: pointer/object-size query object backed by the active range query.
    - `gimple *m_stmt`: current statement being analyzed.
- `friend class check_array_bounds_dom_walker`: grants the dominator walker access to private state while keeping the traversal mechanism out of the public surface.

## Control Flow
The intended usage is simple: construct the checker for a `function *`, then call `check()`. Internally, the implementation uses the static tree-walk callback `check_array_bounds` to visit operands in each statement and dispatches to `check_array_ref`, `check_mem_ref`, or `check_addr_expr` depending on node kind. `get_value_range` abstracts range extraction for SSA-driven diagnostics.

## Dependencies
- Includes `pointer-query.h`, which pulls in the object-size and range-query substrate needed by `m_ptr_qry`.
- Depends on GCC core types such as `tree`, `gimple`, `irange`, `location_t`, and `function`, supplied indirectly by surrounding GCC headers in translation units that include this file.

## Integration Points
- The implementation file uses this class as the core of the `"bounds"` GIMPLE pass.
- The friend relationship with `check_array_bounds_dom_walker` shows that traversal is performed in dominator order rather than as a standalone statement iterator.
- `pointer_query` storage inside the class indicates tight coupling with ranger/VRP state for diagnostics.

## Risks
- The header intentionally exposes only a narrow API; consumers must rely on the implementation's pass wiring rather than invoke private callbacks directly.
- `m_stmt` is mutable shared state during traversal, so the class is not reentrant and assumes single-pass sequential use.
- Because `pointer_query` is initialized from the active range query, misuse outside the expected pass context could yield poor or invalid results.

## Test/Build Signals
- Build health mainly comes from successful compilation of `gimple-array-bounds.cc`; this header has no standalone behavior.
- Useful validation is indirect: the pass should still compile and diagnose correctly after changes to pointer-query or range-query interfaces.
- The friend declaration and private callback signature are part of the pass integration contract; signature mismatches would fail compilation quickly.
