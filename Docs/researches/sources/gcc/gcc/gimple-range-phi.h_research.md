# Research: sources/gcc/gcc/gimple-range-phi.h

## Purpose
`gimple-range-phi.h` declares the PHI-cycle analysis layer for ranger. Its job is to recognize specific recurrent PHI patterns, derive a usable range for the whole cycle, and publish that range back into a `range_query`.

## Important APIs/Data Structures
The central data structure is `phi_group`, representing a set of SSA names that are all PHI definitions in one analyzable cycle. A group tracks:
- `bitmap m_group`: the SSA-name membership set.
- `gimple *m_modifier`: the single non-PHI modifier statement associated with the cycle, if any.
- `unsigned m_modifier_op` and `tree m_modifier_name`: which operand of the modifier is the group member and which SSA name participates.
- `int_range_max m_vr`: the derived range shared by the whole cycle.

Its notable APIs are `group()`, `range()`, `modifier_stmt()`, `dump()`, and the internal helpers `calculate_using_modifier`, `refine_using_relation`, and `is_modifier_p`.

`phi_analyzer` owns the discovery process. It exposes `operator[]` to retrieve the `phi_group` for a given SSA name, and `dump()` for diagnostics. Internally it keeps:
- `m_work`: DFS-style worklist while exploring a candidate cycle.
- `m_simple`: bitmap of processed PHIs that were not grouped.
- `m_current`: bitmap for the candidate group currently under construction.
- `m_phi_groups`: heap-owned discovered groups.
- `m_tab`: version-indexed lookup table from SSA name to group.
- `m_bitmaps`: obstack used to allocate the bitmap sets.

The free function `phi_analysis(range_query &q)` is the public entry point that runs analysis and exports discovered ranges through the supplied query.

## Control Flow
The intended control flow is simple:
1. Call `phi_analysis(query)`.
2. Construct a `phi_analyzer`, which scans the current function's PHIs.
3. For each candidate PHI, attempt to form a cycle group with at most one initializer and one modifier.
4. If successful, compute a range for the group and push it back into `query.update_range_info`.

`operator[]` offers a read-only lookup surface once analysis has already populated `m_tab`.

## Dependencies
This header depends on GCC SSA, PHI, bitmap, and range-query abstractions. It relies specifically on `range_query`, `irange`/`vrange`, `gphi`, `gimple`, relation kinds, and GCC vector/bitmap infrastructure.

## Integration Points
The PHI analyzer is not a standalone pass; it is a helper layer intended to enrich ranger/global range information. The `phi_analysis` comment explicitly says discovered ranges are exported through `set_range_info` via the supplied query, making the feature an optimization and precomputation step for the wider range engine.

## Risks
The declared model is intentionally narrow: only PHI-only cycles with at most one initializer and one modifier qualify. Anything more complex falls back out of this subsystem. That constraint protects soundness, but it also means clients should not assume the analyzer covers arbitrary induction-variable shapes. The comments also hint that symbolic initial values and modifier detection are easy to get wrong if definitions or edge structure are more complex than the supported pattern.

## Test/Build Signals
There are no test hooks in the header, but it declares dump support and an explicit one-shot analysis entry point. Its results feed ranger state, so it is indirectly exercised anywhere the range engine consults preseeded SSA range info.
