# Research: sources/gcc/gcc/analyzer/supergraph-fixup-locations.cc

## Purpose
`supergraph-fixup-locations.cc` repairs `supernode::m_loc` values after supergraph construction. Its goal is to reduce `UNKNOWN_LOCATION` nodes by propagating usable source locations forward through simple one-predecessor chains.

## Important APIs/Data Structures
- Anonymous `location_fixer` class: encapsulates the pass state.
- `supergraph_manipulation::worklist`: queue with bitmap-backed duplicate suppression, defined in `supergraph-manipulation.h`.
- `location_fixer::stats`: tracks iterations and copies for logging.
- `supergraph::fixup_locations(logger *)`: public pass entry point implemented here.

## Control Flow
- `location_fixer` constructor scans `sg.m_nodes` and queues only nodes whose `m_loc` is `UNKNOWN_LOCATION`.
- `supergraph::fixup_locations` wraps execution in `TV_ANALYZER_SUPERGRAPH_FIXUP_LOCATIONS`, then repeatedly pops nodes from the worklist.
- `location_fixer::consider_node` exits early if a node already has a useful location.
- For nodes with exactly one predecessor, it copies the predecessor's location if that predecessor already has a useful location, increments stats, logs the action, and requeues all successors so the propagation wave continues forward.
- Nodes with multiple predecessors or predecessors lacking useful locations are left unchanged.

## Dependencies
- Includes `analyzer/common.h`, `timevar.h`, `analyzer/supergraph.h`, `analyzer/analyzer-logging.h`, and `analyzer/supergraph-manipulation.h`.
- Uses analyzer logging helpers (`LOG_SCOPE`, `log_nesting_level`) and GCC location helpers like `useful_location_p`.
- Accesses `supergraph` internals (`m_nodes`, `m_preds`, `m_succs`, `m_loc`, `m_id`) directly, so it relies on friend-level or same-namespace implementation access rather than a narrow public API.

## Integration Points
- Intended to run after supergraph construction and before visualization or downstream analyses that rely on readable source locations.
- Complements logic in `supergraph.cc` that assigns entry/exit/basic-block-derived locations during creation; this file only fills remaining gaps.
- Supernode dot dumping in `supergraph.cc` explicitly expects this pass to reduce `UNKNOWN_LOCATION` noise.

## Risks
- Propagation is intentionally conservative: it only handles the single-predecessor case, so join nodes or disconnected structures can remain location-less.
- Copying predecessor locations may blur distinctions between control points when source mapping is sparse, improving readability but reducing exactness.
- The pass mutates nodes in place and relies on queueing discipline; if node IDs become inconsistent with the bitmap worklist, progress could break.

## Test/Build Signals
- Compiled only with `ENABLE_ANALYZER`.
- Timed under `TV_ANALYZER_SUPERGRAPH_FIXUP_LOCATIONS`.
- No file-local selftests; correctness signals come from logging stats, dot dumps, and the reduction of `UNKNOWN_LOCATION` markers in later diagnostics.
