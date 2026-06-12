# Research: sources/gcc/gcc/analyzer/region-model-reachability.h

## Purpose

This header declares `reachable_regions`, a helper that computes which abstract memory regions and symbolic values are reachable from a `region_model`, and which of those reachable objects must be treated as mutable. The class is explicitly intended for two analyzer workflows: handling unrecognized calls that may cause escapes, and leak detection via reachable `svalue` discovery ([sources/gcc/gcc/analyzer/region-model-reachability.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/analyzer/region-model-reachability.h:26), [sources/gcc/gcc/analyzer/region-model-reachability.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/analyzer/region-model-reachability.h:33)).

## Important APIs/Data Structures

The public API breaks the task into initialization, traversal, and reporting. `init_cluster_cb` and `init_cluster` seed reachability from store clusters; `add` marks a region’s base cluster as reachable and recursively explores values; `handle_sval` and `handle_parm` ingest standalone values with mutability determined either from the pointer type itself or from an explicit parameter type; and `mark_escaped_clusters` pushes the final mutable-set result back into the store and context ([sources/gcc/gcc/analyzer/region-model-reachability.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/analyzer/region-model-reachability.h:40), [sources/gcc/gcc/analyzer/region-model-reachability.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/analyzer/region-model-reachability.h:64)).

The class stores two partitions of base regions and two partitions of values. `m_reachable_base_regs` and `m_reachable_svals` record all discovered live objects, while `m_mutable_base_regs` and `m_mutable_svals` track the subset that can be changed through non-const access paths ([sources/gcc/gcc/analyzer/region-model-reachability.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/analyzer/region-model-reachability.h:109), [sources/gcc/gcc/analyzer/region-model-reachability.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/analyzer/region-model-reachability.h:121)). Iterators over each set are exposed directly, so callers can consume the computed frontier without copying.

## Control Flow

The header indicates a graph traversal driven by clusters and pointer-bearing values. The expected call pattern is: construct from a `region_model`, initialize from store clusters, add explicit roots or parameters, then optionally mark mutable clusters as escaped. Mutability is a first-class control signal throughout the API, with `add` and `handle_parm` carrying a boolean or parameter-derived mutability choice that affects both set membership and subsequent escape processing ([sources/gcc/gcc/analyzer/region-model-reachability.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/analyzer/region-model-reachability.h:47), [sources/gcc/gcc/analyzer/region-model-reachability.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/analyzer/region-model-reachability.h:59)).

## Dependencies

The header is tightly coupled to analyzer internals. It references `region_model`, `store`, `region`, `svalue`, `region_model_context`, `pretty_printer`, `hash_set`, `svalue_set`, and GCC `tree` types ([sources/gcc/gcc/analyzer/region-model-reachability.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/analyzer/region-model-reachability.h:38), [sources/gcc/gcc/analyzer/region-model-reachability.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/analyzer/region-model-reachability.h:101)). The reliance on `svalue_set` and region pointer comparisons implies surrounding analyzer infrastructure must provide stable identity and ordering for these objects.

## Integration Points

The comments define the integration points directly: `region_model::handle_unrecognized_call` uses this class to decide which clusters should escape, and `program_state::detect_leaks` uses the reachable `svalue` results to determine which objects remain live versus leaked ([sources/gcc/gcc/analyzer/region-model-reachability.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/analyzer/region-model-reachability.h:28), [sources/gcc/gcc/analyzer/region-model-reachability.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/analyzer/region-model-reachability.h:32)). `mark_escaped_clusters` also ties the class into `region_model_context`, so function-region escapes can inform further analyzer exploration.

## Risks

The main semantic risk visible from the interface is conflating reachability with mutability. The class tracks both, but callers have to choose the correct entry point and pass the right mutability information; otherwise the analyzer could either miss escapes or over-approximate them. Exposing raw iterators to internal sets is efficient but assumes callers will not depend on any specific iteration order. Another risk is that the API treats parameter constness and pointee constness as a key signal for escape severity, so mismatches between GCC type qualifiers and the analyzer’s intended escape model could skew results.

## Test/Build Signals

This header is small and declarative, so the immediate build signal is successful analyzer compilation with consistent declarations and dependent type definitions ([sources/gcc/gcc/analyzer/region-model-reachability.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/analyzer/region-model-reachability.h:21)). Relevant runtime regression signals are leak-detection tests, unrecognized-call escape tests, and any debug dumps that iterate the reachable or mutable sets. There are no standalone tests or inline assertions beyond the API shape.
