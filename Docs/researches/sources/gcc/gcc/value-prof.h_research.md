# Research: sources/gcc/gcc/value-prof.h

## Purpose
This header declares GCC's value-profiling model: the histogram kinds that can be collected, the per-statement histogram record shape, and the APIs used to request profiling, attach counter data, and run profile-guided transformations.

## Important APIs/Data Structures
The key enum is `hist_type`, with histogram classes for interval values, powers of two, top-N values, indirect calls, averages, bitwise IOR alignment, and time profiling. The main data structure is `histogram_value_t`, which stores the profiled expression, owning statement, counter array, linked-list chaining, histogram kind, counter count, owning function, and kind-specific payload such as interval bounds. Important APIs include `gimple_find_values_to_profile`, `gimple_value_profile_transformations`, histogram attachment/removal utilities, `verify_histograms`, `free_histograms`, `stringop_block_profile`, `gimple_ic`, `get_nth_most_common_value`, profiler-generation hooks like `gimple_gen_topn_values_profiler`, and profile-id lookup via `find_func_by_profile_id`.

## Control Flow
The header describes the lifecycle rather than executing it. A pass first calls `gimple_find_values_to_profile` to discover instrumentation opportunities, profiling code later fills counters, and `gimple_value_profile_transformations` consumes the resulting histograms to specialize statements. Histograms are modeled as per-statement linked lists hanging off a function-local lookup table.

## Dependencies
This interface depends on GCC tree/GIMPLE types, `gcov_type`, `vec`, `edge`, `cgraph_node`, and LTO streaming classes. It also assumes coverage counter numbering via `GCOV_FIRST_VALUE_COUNTER`.

## Integration Points
The header is the contract between instrumentation generation, profile data loading, and optimization consumers. Multiple files participate: `tree-profile.cc` generates runtime counters, profile reading code populates `histogram_value_t` instances, and `value-prof.cc` performs the actual transformations.

## Risks
The structure exposes many ownership conventions: callers allocate histograms, attach them to functions, and must eventually free or move them correctly. The linked-list model also assumes at most one histogram per type per statement in practice, a limitation noted in the implementation comments.

## Test/Build Signals
Validation is largely indirect through `value-prof.cc` verification and profile-guided optimization tests. Build-time failures would usually come from mismatched declarations across the profiling pipeline rather than from this header alone.
