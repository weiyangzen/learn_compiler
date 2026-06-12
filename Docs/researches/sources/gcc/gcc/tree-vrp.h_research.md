# Research: sources/gcc/gcc/tree-vrp.h

## Purpose
This header exposes the reusable public support API for GCC's value range propagation subsystem. It is intentionally narrow: rather than defining the pass machinery itself, it declares helper functions that other middle-end code can call for symbolic value comparison, bitmask-based range narrowing, switch-label lookup, and overflow-test recognition.

## Important APIs/Data Structures
- `int compare_values(tree, tree)`: convenience wrapper for comparing two values when no strict-overflow result is needed.
- `int compare_values_warnv(tree, tree, bool *)`: fuller comparison routine that can report when the result depends on assuming undefined signed overflow.
- `enum value_range_kind intersect_range_with_nonzero_bits(...)`: refines a range or anti-range according to a nonzero-bit mask and sign interpretation.
- `bool find_case_label_range(gswitch *, tree, tree, size_t *, size_t *)`: maps a scalar `[min, max]` range to the span of matching switch case labels.
- `tree find_case_label_range(gswitch *, const irange *vr)`: asks whether a switch operand range maps to a unique case label or default.
- `bool find_case_label_index(gswitch *, size_t, tree, size_t *)`: binary-search helper for switch labels.
- `bool overflow_comparison_p(tree_code, tree, tree, tree *)`: recognizes comparisons that are semantically overflow tests and synthesizes a replacement bound.

The header itself defines no classes or structs; it relies on types like `tree`, `gswitch`, `irange`, `wide_int`, `signop`, and `value_range_kind` from included GCC range and tree headers.

## Control Flow
There is no executable control flow in the header, but the declared API implies the main usage patterns:
- range-aware code can compare trees with `compare_values*` before folding conditions or checking symbolic ordering;
- VRP and switch simplifiers can use `find_case_label_*` to connect operand ranges to reachable switch labels;
- optimizers with bitmask facts can call `intersect_range_with_nonzero_bits` to tighten ranges without recomputing them from scratch;
- comparison folding can detect unsigned wraparound idioms through `overflow_comparison_p`.

## Dependencies
- Direct include: `value-range.h`.
- Indirectly depends on GCC core tree/range types being available in translation units that include it.
- The signatures show tight coupling to GCC's internal `tree`, `gswitch`, `irange`, `wide_int`, and range-kind abstractions.

## Integration Points
- This header is the exported surface used by `tree-vrp.cc` and any other GCC middle-end code that needs these VRP helpers.
- It sits below the full VRP pass layer: clients can use these helpers without depending on the pass classes or ranger-folder implementations.
- The switch and comparison helpers make it a practical utility header for both range propagation and other folding/CFG simplification passes.

## Risks
- Because the API surface is small and generic, semantic changes in any declaration can affect many callers even though the header itself is simple.
- The functions declared here operate on nuanced GCC internal representations; misuse by callers that ignore signedness, overflow rules, or `irange` semantics could produce unsound folding.
- The lack of local abstractions in the header means type correctness and semantics are enforced almost entirely by the implementation in `tree-vrp.cc`.

## Test/Build Signals
- The primary build signal is whether users of these declarations still compile against `tree-vrp.cc` implementations and `value-range.h` types.
- Behavioral signals come indirectly from GCC VRP, switch-folding, and overflow-detection tests that exercise the declared helpers.
- Since the header is declaration-only, failures here typically manifest as link errors, signature mismatches, or regressions in passes that consume these helpers.
