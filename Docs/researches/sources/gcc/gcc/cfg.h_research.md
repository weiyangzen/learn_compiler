# Research: sources/gcc/gcc/cfg.h

## Purpose
`cfg.h` declares GCC's shared control-flow graph interface and defines the per-function `control_flow_graph` container that `cfg.cc` manages. It is the public contract for creating, mutating, inspecting, and annotating CFGs, along with a small RAII utility for borrowing temporary block or edge flag bits safely.

## Important APIs/Data Structures
`enum profile_status_d` records the provenance of profile data: absent, guessed, or read from instrumentation. This status informs whether consumers should trust count and probability metadata.

`struct control_flow_graph` is the central per-function data structure. Its fields include:

- Entry and exit sentinel block pointers.
- The indexed basic-block array and label-to-block map.
- Counts of blocks, edges, and last allocated block number.
- Dominator and post-dominator availability state plus dominance-tree sizes.
- Profile status and maximum block count information.
- Dynamic masks of currently allocated temporary edge and block flags.
- A `full_profile` boolean indicating whether both edges and blocks are fully profiled.

The declared API covers all major CFG actions: initialization, block and edge mutation, aux allocation, dumping and debugging, profile scaling, and original-copy bookkeeping.

The header also defines a generic template `auto_flag<T>` and two concrete wrappers, `auto_edge_flag` and `auto_bb_flag`. These objects claim one unused bit from the function's allocated flag mask on construction and release it on destruction.

## Control Flow
Most runtime control flow lives in `cfg.cc`, but this header shapes how clients use it. A typical client sequence is:

1. Operate on the function's `control_flow_graph` through declared mutation helpers rather than editing raw vectors.
2. Optionally allocate temporary edge or block flags using `auto_edge_flag` or `auto_bb_flag`.
3. Clear those temporary flags from the actual CFG objects before the RAII wrapper exits, because the wrapper only releases the bit allocation, not the per-edge or per-block flag values.
4. Use profile and original-copy helpers when a transformation changes execution counts or duplicates CFG structure.

`auto_flag` itself contains meaningful control flow. It finds a free bit using `ffs_hwi`, rejects exhaustion with `gcc_unreachable`, marks the bit in the shared allocation mask, and later clears exactly that bit in the destructor.

## Dependencies
`cfg.h` depends on `dominance.h` and on GCC core types such as `basic_block`, `edge`, `function`, `profile_count`, `profile_probability`, `loop`, and `vec`. It also assumes GCC assertion utilities and bit helpers are available to the translation unit.

The RAII helpers are coupled to the meaning of `fun->cfg->edge_flags_allocated` and `bb_flags_allocated`, so the header depends on the flag universe defined elsewhere, notably through `cfg-flags.def`.

## Integration Points
This header is included by optimization passes and CFG utilities across GCC. It is the stable interface layer between pass code and the low-level implementation in `cfg.cc`.

Its RAII classes are a practical integration point for passes that need temporary mark bits without globally reserving new flag constants. That lowers coordination cost across many independently developed transformations.

## Risks
The `control_flow_graph` struct exposes many fields directly, which is efficient but makes misuse possible. Passes can observe or even mutate low-level state outside helper APIs if they are not disciplined.

The RAII flag helpers prevent bit-allocation leaks, but they do not clear the actual flags stored on edges or blocks. The comment explicitly warns that callers must clear those bits manually from CFG objects before the wrapper goes out of scope.

Another risk is assuming profile or dominance state is valid without checking the associated status fields.

## Test/Build Signals
This header provides strong compile-time signals because the API is heavily typed and the `auto_flag` template uses assertions and unreachable checks to catch exhausted or inconsistent flag allocation states.

Runtime validation mainly comes from passes using the API correctly: dominance-aware transformations, profile-updating rewrites, and temporary-flag users should all be covered by CFG verifier runs, dump inspection, and stress tests with many concurrent flag consumers.
