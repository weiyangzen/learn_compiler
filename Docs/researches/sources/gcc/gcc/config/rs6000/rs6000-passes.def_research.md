# Research: sources/gcc/gcc/config/rs6000/rs6000-passes.def

## Purpose
`rs6000-passes.def` is the RS/6000 target-specific pass placement file. It does not implement algorithms itself; instead it declares where RS/6000-only passes are spliced into GCC’s global pass pipeline.

## Important APIs/Data Structures
- Pass placement macros documented in the file header:
  - `INSERT_PASS_AFTER`
  - `INSERT_PASS_BEFORE`
  - `REPLACE_PASS`
- Actual placements in this file:
  - `INSERT_PASS_BEFORE (pass_cse, 1, pass_analyze_swaps);`
  - `INSERT_PASS_BEFORE (pass_sched2, 1, pass_pcrel_opt);`

## Control Flow
The file contributes to pass-manager construction rather than runtime execution flow.

1. During pass pipeline assembly, GCC consumes this definition file.
2. The swaps pass is inserted before the first `pass_cse` instance so the backend can normalize little-endian VSX swap patterns before generic RTL cleanup.
3. The PC-relative optimization pass is inserted before the first `pass_sched2` instance so it can rewrite eligible address+memory pairs into `PCREL_OPT` forms before late scheduling.

The comments in the file describe the intended semantics of both insertions, which is effectively the design rationale for their placement.

## Dependencies
- The file assumes the pass manager understands the `INSERT_PASS_*` macros.
- It depends semantically on the existence of:
  - `pass_analyze_swaps` from `rs6000-p8swap.cc`
  - `pass_pcrel_opt` from `rs6000-pcrel-opt.cc`
- It also depends on stable anchor passes (`pass_cse`, `pass_sched2`) being present in the surrounding GCC pipeline.

## Integration Points
- This file is the bridge between pass implementations and the actual GCC pass sequence.
- `rs6000-protos.h` exposes the pass factory functions that make the concrete pass implementations available to the target backend.
- The comments tightly couple placement to backend intent: the swaps pass should run before broad RTL optimization, while the PCREL pass should run late enough to see stable addressing but before final scheduling.

## Risks
- The file is tiny, but placement errors here have outsized impact because they can silently change backend behavior without changing pass code.
- If upstream pass names, numbering, or scheduling assumptions change, these insertions can become misplaced or stop matching the intended optimization window.
- Both entries are target-specific and timing-sensitive; moving them later could reduce optimization opportunities, while moving them earlier could expose less-stable RTL.

## Test/Build Signals
- There is no executable logic here, so the primary build signal is that pass registration compiles and links with the referenced pass implementations.
- A missing pass symbol or broken pass factory would surface as build or registration failure rather than a runtime failure inside this file.
- Backend RTL dumps are the practical verification signal: the pass names should appear at the expected locations in the RS/6000 pipeline.
