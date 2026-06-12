# Research: sources/gcc/gcc/gimple-streamer-in.cc

## Purpose
This file reads serialized GIMPLE IL back into GCC function CFGs during LTO or other streaming-based workflows. It reconstructs statements, PHIs, block counts/flags, EH-region associations, and selected statement metadata such as locations, lexical blocks, alias-reset state, and histogram values.

## Important APIs/data structures
- `input_bb(...)`: the exported entry point declared in `gimple-streamer.h`. It reconstructs one basic block from an `lto_input_block`.
- `input_phi(...)`: local helper that rebuilds one PHI node, including argument edges and per-argument location/block data.
- `input_gimple_stmt(...)`: local helper that deserializes one GIMPLE statement record.
- Key streamed metadata and helper types:
  - `enum LTO_tags`
  - `bitpack_d`
  - `class lto_input_block`
  - `class data_in`
  - `profile_count`
- Uses SSA and CFG helpers such as `SSANAMES(fn)`, `create_phi_node`, `add_phi_arg`, `gsi_insert_after`, `add_stmt_to_eh_lp`, and `BASIC_BLOCK_FOR_FN`.

## Control flow
`input_bb` assumes `cfun == fn`, because many GIMPLE helpers rely on the current function singleton. It reads the block index, finds the corresponding `basic_block`, restores profile count and flags, and optionally rescales counts using `count_materialization_scale`.

If the incoming tag is `LTO_bb0`, the block has no statements and the function returns immediately. Otherwise:
1. start a statement iterator on the block
2. repeatedly read statement tags until a `LTO_null` delimiter
3. for each tag, call `input_gimple_stmt`
4. insert the new statement into the block
5. read either an EH-region marker or null, and if present, attach the statement to that EH landing-pad region
6. after statement termination, read PHI records until another `LTO_null`

`input_gimple_stmt` handles the statement-level reconstruction:
- decodes `LTO_tags` into `gimple_code`
- reads the tuple header from a bitpack, including operand count, warning bits, volatility, histogram-presence bit, and subcode
- restores source location and lexical block
- dispatches by statement code to read specialized payloads such as EH region IDs, ASM counts/string, transaction labels, or generic operand vectors
- for generic operands, undoes the `MEM_REF(ADDR_EXPR(...), 0)` wrapping used during output when the wrapped decl is eligible to be restored directly
- restores call metadata such as internal function IDs or function type
- reattaches SSA definition statements for LHS/results and ASM outputs
- clears call alias info, marks the statement modified so operand vectors can be rebuilt later, and streams histogram data when present

`input_phi` restores PHIs carefully by source-block identity rather than serialized predecessor order. It reads the destination SSA result version, creates the PHI, then for each predecessor:
- reads the defining tree
- reads the source BB index
- scans the current block's predecessor edges to find the matching edge
- adds the PHI argument on that edge
- restores the PHI-argument location/block data

## Dependencies
- serialization framework: `gimple-streamer.h`, `tree-streamer.h`, `lto_input_block`, `data_in`
- core IL types: `tree.h`, `gimple.h`
- SSA/CFG state: `ssa.h`, `gimple-iterator.h`
- EH and profile metadata: `tree-eh.h`, `value-prof.h`
- callgraph/function context: `cgraph.h`
- general backend/core GCC headers: `config.h`, `system.h`, `coretypes.h`, `backend.h`

## Integration points
- Called from higher-level LTO/tree streaming code through the exported `input_bb` declaration in `gimple-streamer.h`.
- Consumes output produced by the symmetric writer in `gimple-streamer-out.cc`; the two files must agree on record ordering, delimiters, wrapped globals, and per-statement payload formats.
- Restores SSA-name definition links and EH-region membership, so downstream SSA consumers and exception-handling logic depend on this file restoring consistent IR state.
- Histogram streaming connects it to value profiling data; location/block restoration connects it to diagnostics and debug info.

## Risks
- Reader/writer format drift is the dominant risk: any mismatch with `gimple-streamer-out.cc` can corrupt IL reconstruction in non-obvious ways.
- PHI reconstruction depends on finding the predecessor edge by source block after CFG rebuild; if CFG reconstruction changes or duplicates edges unexpectedly, PHI argument placement becomes fragile.
- The unwrap of synthetic `MEM_REF` nodes is intentionally selective. If the conditions are wrong, prevailing-decl replacement and type consistency can regress.
- The code assumes `cfun` is already set correctly; misuse from a caller would break many helper operations without a local recovery path.

## Test/build signals
- The single exported entry point `input_bb` is the clearest integration signal: this unit is part of GCC's GIMPLE/LTO deserialization path.
- Use of `lto_tag_check_set`, `streamer_read_record_start`, and symmetric null delimiters indicates a strict binary protocol that should be exercised by round-trip LTO tests.
- The function rescales profile counts during materialization, so profile-preservation tests are relevant in addition to plain structural correctness tests.
- There are no standalone tests here; confidence comes from GIMPLE/LTO round-trip, EH, SSA, and profile-data tests that deserialize streamed IL.
