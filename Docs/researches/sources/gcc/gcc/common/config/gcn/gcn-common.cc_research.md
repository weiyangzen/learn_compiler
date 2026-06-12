# Research: sources/gcc/gcc/common/config/gcn/gcn-common.cc

## Purpose
This file defines the common optimization and unwind defaults for the GCN backend.

## Important APIs/Data Structures
The main objects are `gcn_option_optimization_table` and `gcn_except_unwind_info`. The optimization table enables frame-pointer omission at `-O3` and above, and the unwind hook returns `UI_TARGET`.

## Control Flow
Behavior is simple: the unwind hook ignores options and always selects the target-specific unwind mode, while the optimization table injects one high-level optimization default.

## Dependencies
The file depends on GCN target macros, the common hook layer, and GCC's unwind-type enum.

## Integration Points
Its hook overrides are exported through `targetm_common` and therefore affect both generic optimization default handling and exception setup for GCN.

## Risks
As with other `UI_TARGET` backends, correctness depends on the downstream runtime and backend unwind implementation being present and consistent.

## Test/Build Signals
Signals include expected unwind selection and optimization-default behavior in GCN target tests.
