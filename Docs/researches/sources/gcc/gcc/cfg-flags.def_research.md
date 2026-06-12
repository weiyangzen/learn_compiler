# Research: sources/gcc/gcc/cfg-flags.def

## Purpose
`cfg-flags.def` is the single-source enumeration file for control-flow graph flag bits used on GCC basic blocks and edges. Rather than hardcoding flag lists in multiple places, GCC includes this file with different macro definitions to generate enums, masks, and human-readable names consistently.

## Important APIs/Data Structures
The file is macro-driven rather than function-driven. Its two public mechanisms are:

- `DEF_BASIC_BLOCK_FLAG(NAME, IDX)` for basic-block flags.
- `DEF_EDGE_FLAG(NAME, IDX)` for edge flags.

The data it defines is semantically rich. Basic-block flags include creation state, reachability hints, irreducible-loop marking, scheduling restrictions, hot/cold partitioning, duplication state, RTL-vs-GIMPLE format marking, and general temporary visitation bits.

Edge flags cover fallthrough semantics, abnormal control flow, EH and sibcall behavior, fake exit connectivity, DFS back-edge marking, irreducible-loop hints, GIMPLE true or false edge polarity, executability, section crossing, loop exits, transactional memory edges, and pass-local ignore markers.

The file also embeds policy in comments. Some flags such as `BB_HOT_PARTITION` and `BB_COLD_PARTITION` are required to survive `clear_bb_flags`, while most others are temporary and should not be trusted across passes.

## Control Flow
There is no runtime control flow in the file itself. Its compile-time control flow is inclusion-based:

1. A client defines `DEF_BASIC_BLOCK_FLAG` or `DEF_EDGE_FLAG`.
2. The client includes `cfg-flags.def`.
3. The macro invocations expand into enums, tables, masks, or debug strings.

The defensive `#error` at the top ensures the file is never included without one of the generating macros being defined.

## Dependencies
The file depends only on the inclusion convention established by its clients. It is intentionally low-level and avoids including other headers or using GCC types directly.

Its real dependency is semantic: all CFG-manipulation code must agree on the meaning and persistence rules of the bits it defines.

## Integration Points
This file is integrated into CFG infrastructure and debugging code. For example, consumers can generate bit constants like `BB_*` and `EDGE_*`, and dumping logic can reuse the same ordered names to print flag sets without drifting from the actual bit assignments.

Because both basic-block and edge flags are centralized here, the file acts as a coordination point between analysis passes, cleanup passes, CFG verifiers, and debug dumping code.

## Risks
The primary risk is index stability. Changing an `IDX` reassigns a bit position globally, which can silently break code that assumes a particular bit layout or combines masks compiled from this file.

Another risk is semantic overreach by passes. Several comments explicitly warn that most flags are temporary and may be cleared, so code that assumes a flag remains valid across arbitrary CFG transformations is brittle.

## Test/Build Signals
The `#error` guard provides a direct build-time signal if the file is included incorrectly. Downstream compile errors or dump mismatches will also surface quickly if macro clients drift from the expected arity or if a flag name is changed inconsistently.

Runtime validation usually appears indirectly through CFG dumps, verifiers, and pass behavior. If flag names or meanings are wrong, edge and block dumps become misleading and later passes may mis-handle reachability, partitioning, or exceptional control flow.
