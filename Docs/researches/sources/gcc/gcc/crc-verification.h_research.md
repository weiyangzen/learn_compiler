# Research: sources/gcc/gcc/crc-verification.h

## Purpose
`crc-verification.h` declares the CRC symbolic-execution engine and the top-level helper used to compare symbolic loop results against an LFSR model.

## Important APIs/data structures
- `class crc_symbolic_execution`
  - Constructor: `crc_symbolic_execution(class loop *loop, gphi *output_crc)`
  - Destructor frees owned symbolic states through `state::clear_states`.
  - Public entry points:
    - `std::pair<tree, value *> extract_polynomial(...)`
    - `bool symb_execute_crc_loop()`
    - `const vec<state *> &get_final_states()`
    - `bool is_last_iteration()`
  - Private helpers cover loop traversal, branch resolution, phi assignment, state retention, and statement execution.
- Non-member API: `bool all_states_match_lfsr(value *, bool, tree, const vec<state *> &);`
- Primary data structures referenced from outside the file:
  - `vec<state *>`
  - `class loop`
  - `gphi`
  - symbolic `value` objects from `sym-exec-state.h`

## Control flow
The header contains no executable logic, but the API shape implies a two-phase usage model:
1. construct `crc_symbolic_execution` around a candidate loop,
2. either run symbolic loop execution or polynomial extraction,
3. inspect final states and compare them with `all_states_match_lfsr`.

Ownership is also part of the control contract: the class manages heap-allocated `state` objects internally and clears them on destruction.

## Dependencies
- Includes `cfgloop.h` and `sym-exec/sym-exec-state.h`, making loop and symbolic-state types directly visible.
- Depends on GCC tree/GIMPLE forward visibility through included core headers and the concrete definitions used by clients.
- Implemented by [sources/gcc/gcc/crc-verification.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/crc-verification.cc:1).

## Integration points
- Included by the CRC-recognition subsystem that orchestrates candidate-loop analysis.
- The constructor requires a `loop *` and an optional output-CRC phi node, so clients must already have performed loop discovery and relevant SSA analysis.
- The free function `all_states_match_lfsr` provides a separate post-processing hook after symbolic execution.

## Risks
- The header exposes `gphi *` in signatures without introducing a lighter abstraction layer, so users are coupled directly to GIMPLE SSA details.
- State ownership is encapsulated but nontrivial; consumers must not assume returned `state *` or `value *` lifetimes outlive the owning object without checking deeper invariants.
- Because this header includes the symbolic-execution state header directly, API churn there propagates here immediately.

## Test/build signals
- Build signal: declaration/definition agreement with `crc-verification.cc` and compatibility with loop/GIMPLE/symbolic-state headers.
- Runtime validation is indirect through CRC recognition and symbolic execution tests that instantiate the class and exercise its public methods.
