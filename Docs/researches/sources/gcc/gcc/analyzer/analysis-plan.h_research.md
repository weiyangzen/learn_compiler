# Research: sources/gcc/gcc/analyzer/analysis-plan.h

## Purpose
`analysis-plan.h` declares the analyzer planning object that encapsulates interprocedural policy decisions, especially function ordering and call-summary usage.

## Important APIs/Data Structures
- `analysis_plan : public log_user`
  - constructor/destructor
  - `cmp_function(function *, function *) const`
  - `use_summary_p(const cgraph_edge *) const`
- Internal fields:
  - `m_sg`
  - `m_cgraph_node_postorder`
  - `m_num_cgraph_nodes`
  - `m_index_by_uid`
- `DISABLE_COPY_AND_ASSIGN (analysis_plan)` prevents accidental copying.

## Control Flow
- The header establishes `analysis_plan` as a query object:
  - construct once with a `supergraph` and logger,
  - use `cmp_function` wherever work ordering is needed,
  - use `use_summary_p` when deciding whether to analyze a call context-sensitively or through a summary.
- No inline logic beyond exposing the class shape.

## Dependencies
- Relies on surrounding analyzer/GCC declarations for `log_user`, `supergraph`, `function`, `cgraph_edge`, `cgraph_node`, and `auto_vec<int>`.
- Does not include those headers directly here, so inclusion context matters.

## Integration Points
- Serves as the policy boundary between analyzer execution code and the heuristics implemented in `analysis-plan.cc`.
- Its inheritance from `log_user` ties planning decisions to GCC's analyzer logging framework.
- The class comment explicitly positions it as a work-in-progress extension point for future planning heuristics.

## Risks
- The narrow API hides policy details, which is good for encapsulation but can tempt callers to reimplement adjacent heuristics elsewhere.
- Because the header depends on many ambient forward/complete types, incorrect include layering can produce brittle compile dependencies.
- The plan currently covers only a small subset of analysis policy, so future growth may pressure this interface.

## Test/Build Signals
- Standard header guard `GCC_ANALYZER_ANALYSIS_PLAN_H`.
- No inline tests or assertions.
- The class comment itself is a signal that this interface is expected to evolve as analyzer planning becomes more sophisticated.
