# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/uncore-cache.json

Source group: `group-004491-91e6dfabee97`
Grouped report: `Docs/researches/groups/group-004491-91e6dfabee97_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/uncore-cache.json`

This file is a `perf` PMU event table: a JSON array of named uncore events for the `haswellx` x86 platform. It defines user-facing aliases and raw programming metadata for at least two uncore blocks visible here: `CBOX` cache-box events and `HA` home-agent events. The file’s role is declarative, not executable: it supplies event names, encodings, filters, counter constraints, and descriptive text that `perf` can expose to users.

Important schema fields are consistent across most entries:
- `EventName` is the stable alias exposed to tooling, with families such as `LLC_MISSES.*`, `LLC_REFERENCES.*`, `UNC_C_*`, and `UNC_H_*`.
- `EventCode` and `UMask` define the hardware encoding; many derived aliases share the same `EventCode` and vary only by `UMask` and `Filter`.
- `Filter` carries extra MSR-style qualifiers such as `filter_opc`, `filter_tid`, `filter_nc`, and `filter_state`; several descriptions explicitly warn that only some filter combinations are valid.
- `Counter` constrains usable hardware counters; occupancy-style events often restrict to counter `0`, while most throughput/count events allow `0,1,2,3`.
- `Unit` splits the table between `CBOX` and `HA`, and `PerPkg: "1"` marks these as package-scoped.
- `ScaleUnit` appears where counts map to bytes, commonly `64Bytes`, which matters for interpreting line-based traffic as bandwidth.

The file is structured around a few major integration groups. For `CBOX`, there are high-level LLC aliases derived from TOR insert/occupancy machinery, then lower-level uncore internals: LLC lookups/victims, ring utilization/bounces/starvation, ingress/egress queue retries, SBo credits, TOR inserts, and TOR occupancy. Many `LLC_MISSES.*` and `LLC_REFERENCES.*` aliases are thin specializations of `UNC_C_TOR_INSERTS.MISS_OPCODE` or `UNC_C_TOR_INSERTS.OPCODE`, distinguished only by opcode filters. For `HA`, the file defines request, snoop, tracker, directory, ring, QPI-credit, TAD-region, iMC read/write, and egress-pressure events. Together, these entries form the architecture-specific lookup layer that lets `perf` translate friendly names into model-specific uncore programming.

Visible risks are mostly data-quality and semantics risks rather than control-flow bugs:
- The table is large and repetitive, so copy/paste drift is plausible; several descriptions visibly look mismatched or duplicated relative to event names.
- Some events rely on non-obvious filter semantics documented only in prose, including “non-standard filtering equation” notes for LLC lookups and warnings that invalid filter combinations count nothing.
- Counter restrictions are easy to misuse, especially occupancy events limited to counter `0`.
- Mixed abstraction levels in one file mean user-facing aliases and raw events coexist; changes must preserve both readability and exact hardware encoding.
- Because this is JSON metadata, any typo in `EventName`, `Filter`, `UMask`, or `Unit` would silently corrupt measurement behavior downstream.

Study notes:
- Treat `UNC_C_TOR_INSERTS.*` and `UNC_C_TOR_OCCUPANCY.*` as the core primitives behind many higher-level LLC metrics.
- Read `ScaleUnit` carefully before interpreting counts as bytes or transactions.
- When reviewing or extending this file, compare sibling entries sharing one `EventCode` to spot inconsistent `UMask`/`Filter` combinations quickly.
- Descriptions in this file are part of the effective interface: they encode usage constraints that are not otherwise enforced by the JSON structure.
