# Research: sources/gcc/gcc/gimple-harden-conditionals.cc

## Purpose
This file implements two GIMPLE hardening passes that add redundant conditional checks intended to detect fault-injection-style control corruption. One pass hardens boolean-producing compares (`hardcmp`), and the other hardens terminating conditional branches (`hardcbr`).

## Important APIs/data structures
- Pass classes `pass_harden_compares` and `pass_harden_conditional_branches`, both subclasses of `gimple_opt_pass`.
- `detach_value`: materializes a value-preserving but optimization-resistant copy, often via empty inline asm and optional temporary memory.
- `insert_check_and_trap`: inserts a `gcond`, creates a trap block, rewires branch flags/probabilities, and updates dominators/loop membership.
- `insert_edge_check_and_trap`: splits an edge and inserts the trap check in the new block.
- `non_eh_succ_edge`: helper for blocks with one normal and one EH successor.
- Key GCC IR objects used throughout: `gassign`, `gcond`, `gcall`, `basic_block`, `edge`, `gimple_stmt_iterator`.

## Control flow
- `pass_harden_conditional_branches::execute` snapshots the original block set in a bitmap, visits only those blocks, finds terminal `gcond` statements, computes the inverted comparison with `invert_tree_comparison`, detaches compare operands up front, and then instruments both outgoing edges with opposite-polarity redundant checks that trap on inconsistency.
- `pass_harden_compares::execute` also snapshots original blocks, then walks each block backward looking for compare assignments whose RHS code is a supported comparison opcode. For each candidate it:
  1. Validates scalar/boolean result shape.
  2. Creates a detached copy of the operands.
  3. Inserts a reversed compare assignment.
  4. Splits blocks/edges as needed around debug statements and throwing compares.
  5. Propagates EH metadata when the inserted compare could throw.
  6. Inserts a final `if (orig == reversed) trap` check using `insert_check_and_trap`.

The branch pass must run after the compare pass to avoid re-hardening checks it just inserted, and the file comments state that explicitly.

## Dependencies
- Heavy dependence on GCC middle-end infrastructure: CFG (`tree-cfg.h`, `basic-block.h`, `cfghooks.h`, `cfgloop.h`), SSA (`ssa.h`), EH (`tree-eh.h`), and iterators (`gimple-iterator.h`).
- Uses target/backend interfaces in `detach_value` to decide whether a type can live in general registers or must spill through memory.
- Uses diagnostics and option flags such as `flag_harden_compares` and `flag_harden_conditional_branches`.

## Integration points
- Registered through `make_pass_harden_compares` and `make_pass_harden_conditional_branches`.
- Depends on CFG cleanup and SSA update TODO flags after execution.
- Creates explicit `__builtin_trap` calls, so later CFG cleanup, DCE, and EH handling passes must preserve the intended semantics.
- `detach_value` intentionally interferes with optimization knowledge, so later optimization passes will see extra asm statements and temporaries.

## Risks
- The hardening logic intentionally increases CFG complexity with edge splits and trap blocks; this can affect later optimizations and debug quality.
- Throwing comparisons are tricky: the pass duplicates EH structure and PHI arguments manually, which is a common source of subtle CFG/SSA bugs.
- `detach_value` uses inline asm constraints and target register checks; backend differences may expose corner cases for unusual modes.
- Vector boolean compares are skipped, so protection coverage is incomplete by design.
- The pass relies on complement comparisons from `invert_tree_comparison`; unsupported cases are silently skipped.

## Test/build signals
- Each pass advertises `PROP_cfg | PROP_ssa` requirements and requests `TODO_update_ssa | TODO_cleanup_cfg`.
- The file emits detailed `dump_file` diagnostics when enabled, which is a strong signal that GCC dump-based tests are expected.
- Warnings are not emitted here, but failure modes would typically surface in CFG/SSA verifier passes if block splitting or EH wiring is wrong.
- Build success alone is weak; functional tests need to inspect inserted blocks, traps, and preserved EH behavior.
