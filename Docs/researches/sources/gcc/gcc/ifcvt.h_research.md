# Research: sources/gcc/gcc/ifcvt.h

## Purpose
`ifcvt.h` is the local interface header for RTL if-conversion support. It does not implement transforms itself; instead it defines the state carriers that `ifcvt.cc` uses while recognizing and rewriting conditional control-flow patterns.

## Important APIs/Data Structures
- `struct ce_if_block`
  - Represents an IF-THEN or IF-THEN-ELSE region for conditional execution.
  - Tracks `test_bb`, `then_bb`, `else_bb`, `join_bb`, and `last_test_bb`.
  - Carries counters for multiple test blocks, `&&` / `||` composition, and instruction counts in test/then/else regions.
  - Includes `pass` so diagnostics can report which if-conversion scan pass found the region.
- `struct noce_multiple_sets_info`
  - Supports the multi-set branchless conversion path.
  - Stores indices to rewire source operands, the final target register, an introduced temporary, the original emitted instruction, and whether a true conditional move is required.
- `struct noce_if_info`
  - Main scratch structure for `noce_*` transforms.
  - Holds block pointers, branch instruction, condition and reversed condition, earliest legal insertion point, selected then/else instructions, their `SET_SRC`/`SET_DEST` values, and canonicalization flags such as `then_else_reversed` and `cond_inverted`.
  - Carries profitability metadata: `speed_p`, `original_cost`, `max_seq_cost`.
  - Records `transform_name` for debugging once a conversion succeeds.

## Control Flow
This header is passive. The operational flow happens in `ifcvt.cc`, which fills these structures in stages:
1. Discover a candidate CFG shape and populate block pointers.
2. Parse the controlling branch and derive `cond` / `rev_cond`.
3. Collect then/else instructions and normalize them into `a`, `b`, and `x`.
4. Run a sequence of conversion attempts, updating fields like `transform_name` and cost estimates.
5. Use the stored metadata to emit replacement RTL and rewrite CFG edges.

## Dependencies
- GCC internal types are assumed rather than declared here: `basic_block`, `rtx`, `rtx_insn`, and `auto_vec`.
- `noce_multiple_sets_info` depends on `auto_vec<int>`.
- `noce_if_info` depends on RTL object types and basic-block types defined elsewhere in GCC headers.

## Integration Points
- Included by `ifcvt.cc` to share the scratch structures across the file's helper routines.
- The layout of these structs is part of the internal contract for target-independent noce and conditional-execution helpers.
- `transform_name` and the cost fields are directly consumed by dump/profitability logic in the implementation.

## Risks
- These structs are tightly coupled to `ifcvt.cc`; field additions or semantic changes require synchronized updates in the implementation.
- Several fields encode subtle invariants, such as canonical vs reversed then/else layout and whether `insn_b` is a true ELSE instruction or a preexisting assignment pulled from above the branch.
- Because there are few type-level constraints, misuse is easy if a caller leaves fields partially initialized.

## Test/Build Signals
- This header has no standalone tests or executable logic.
- Build breakage is the main signal: mismatched field names, missing GCC core types, or changed helper expectations in `ifcvt.cc` will fail compilation.
- Debug dumps in `ifcvt.cc` indirectly validate correct population of `pass`, instruction pointers, and `transform_name`.
