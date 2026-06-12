# Research: sources/gcc/gcc/crc-verification.cc

## Purpose
`crc-verification.cc` implements symbolic execution used by GCC's CRC loop recognition logic. It symbolically executes candidate loops, extracts the implied CRC polynomial by running the loop with controlled concrete inputs, and checks whether final symbolic CRC states match an expected LFSR form.

## Important APIs/data structures
- Main class: `crc_symbolic_execution`
  - State containers: `m_states` for active path states, `m_final_states` for completed path states.
  - Loop/context members: `m_crc_loop`, `m_output_crc`, `m_is_last_iteration`.
- Key methods:
  - path execution: `execute_bb_phi_statements`, `execute_bb_gimple_statements`, `execute_bb_statements`
  - branching/state management: `add_condition`, `resolve_condition`, `add_next_bbs`, `add_edge`, `keep_states`, `add_final_state`
  - loop entry setup: `create_initial_state`, `assign_known_vals_to_header_phis`, `assign_calc_vals_to_header_phis`
  - public analysis entry points: `symb_execute_crc_loop`, `extract_polynomial`
  - concrete polynomial execution: `execute_crc_loop`, `assign_vals_to_header_phis`, `determine_index`
- LFSR matching helpers after the class:
  - `polynomial_is_known`
  - `is_one`, `is_a_valid_symb`, `is_a_valid_xor_one`
  - `may_be_xors_condition`, `is_crc_xor_condition`
  - `given_sb_match`, `sb_match`, `lfsr_and_crc_bits_match`
  - `get_origin_of_crc*`, `init_sb_index_and_other_part_begin_end`
  - `lfsr_matches_crc_state`, `is_xor_state`, `get_crc_val`
  - `all_states_match_lfsr`
- External symbolic value model comes from `state`, `value`, and `value_bit` types in `sym-exec/sym-exec-state.h`.

## Control flow
There are two main workflows.

For symbolic loop execution:
1. `symb_execute_crc_loop` creates an initial state for the candidate loop header.
2. It symbolically executes the header's non-phi GIMPLE statements.
3. It processes outgoing edges with an explicit stack, staying inside the loop for one iteration only.
4. `execute_bb_statements` runs phi nodes first, then regular GIMPLE.
5. `resolve_condition` clones state for branch exploration and records symbolic path constraints.
6. When execution leaves the loop, `keep_states` stores the terminal state and may mark `m_is_last_iteration`.

For polynomial extraction:
1. `extract_polynomial` calls `execute_crc_loop`, which seeds header phis with chosen concrete values for CRC/data.
2. The loop executes similarly, but expects exactly one final state.
3. The final state's value for `calculated_crc` is treated as the polynomial candidate.
4. `polynomial_is_known` requires every bit to be concrete.
5. The separate LFSR helpers compare symbolic final states against the expected CRC/LFSR bit relationships, culminating in `all_states_match_lfsr`.

The file is effectively an interpreter over a constrained subset of loop GIMPLE plus a CRC-specific equivalence checker on resulting symbolic bit vectors.

## Dependencies
- Public declaration in [sources/gcc/gcc/crc-verification.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/crc-verification.h:1)
- GIMPLE/SSA/CFG loop infrastructure: `gimple.h`, `ssa.h`, `gimple-iterator.h`, `tree-cfg.h`, `cfganal.h`, `tree-ssa-loop.h`
- Symbolic execution model from `sym-exec/sym-exec-state.h`
- General tree/backend types from `tree.h`, `backend.h`, and loop CFG types from `cfgloop.h`

## Integration points
- Intended to be called by higher-level CRC detection/optimization code that has already identified a candidate loop and relevant phi nodes.
- Consumes loop header/latch/preheader relationships and assumes canonical loop form enough for `loop_preheader_edge` and `loop_latch_edge` to be meaningful.
- Uses `dump_file` and `dump_flags` for detailed tracing, so it participates in GCC's diagnostic dump ecosystem.
- Exposes `all_states_match_lfsr` as a non-member helper for the broader CRC matching pipeline.

## Risks
- The symbolic executor intentionally supports only a limited GIMPLE subset; unsupported assignments, statement kinds, or branch shapes cause the analysis to return false rather than degrade gracefully.
- The algorithm assumes supported CRC cases have at most two active/final states. More complex loops are rejected by design.
- Several comments document heuristics and approximations, such as single-iteration execution, bit-index assumptions in `determine_index`, and restrictions on uses outside the loop.
- State correctness depends on `state::do_operation` semantics for both concrete and symbolic values; bugs there would be interpreted here as false positives or false negatives in CRC recognition.
- The code mixes ownership of heap-allocated `state` objects across vectors and branch splitting, so lifecycle discipline is important.

## Test/build signals
- Build signal: this file sits on top of SSA/GIMPLE loop APIs and the symbolic-execution subsystem, so interface drift in either layer will surface quickly.
- Behavioral signals come from CRC optimization recognition tests, symbolic execution regression tests, and dump-based validation of accepted/rejected loop shapes.
- Failures are likely to appear as missed CRC detections or unsafe recognitions rather than immediate compiler crashes if the unsupported-path checks keep firing.
