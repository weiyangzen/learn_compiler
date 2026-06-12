# Research: sources/gcc/gcc/gimple-streamer-out.cc

## Purpose
This file emits GIMPLE basic blocks, statements, and PHI nodes into GCC's streaming format for LTO-style serialization. It is the writer-side counterpart to `gimple-streamer-in.cc`, preserving enough SSA, EH, location, and profiling metadata for later reconstruction.

## Important APIs/data structures
- `output_bb(struct output_block *, basic_block, struct function *)`: exported writer entry point declared in `gimple-streamer.h`.
- `output_phi(struct output_block *, gphi *)`: serializes one PHI node.
- `output_gimple_stmt(struct output_block *, struct function *, gimple *)`: serializes one statement record.
- Streaming helpers and metadata:
  - `struct output_block`
  - `bitpack_d`
  - `enum LTO_tags`
  - `histogram_value`
- Uses GIMPLE accessors such as `gimple_num_ops`, `gimple_op`, `gimple_location`, `gimple_call_internal_p`, `gimple_histogram_value`, and EH query `lookup_stmt_eh_lp_fn`.

## Control flow
`output_bb` begins by deciding whether the block is empty. It writes either `LTO_bb1` or `LTO_bb0`, then emits block index, profile count, and block flags. If the block has neither statements nor PHIs, serialization stops there.

For non-empty blocks, `output_bb` performs two sequential streams:
1. statement records, each followed by either an EH-region record or `LTO_null`
2. PHI records, followed by a terminating `LTO_null`

`output_gimple_stmt` handles statement emission:
- determines the `gimple_code` and corresponding `LTO_tags` record
- packs tuple metadata into a bitpack: operand count, `no_warning`, `nontemporal_move` for assignments, `has_volatile_ops`, histogram-presence bit, and statement subcode
- writes source location and lexical block
- dispatches by statement kind to write specialized payloads:
  - region numbers for EH-related statements
  - operand counts and assembly string for `GIMPLE_ASM`
  - generic operand vectors for calls/assignments/branches/debug
  - transaction labels for `GIMPLE_TRANSACTION`
- for non-automatic globals and similar bases, temporarily wraps operands inside `MEM_REF(ADDR_EXPR(base), 0)` so LTO merge/read-in can cope with type mismatches on prevailing declarations, then restores the original tree after writing
- emits internal function IDs or function type for calls
- writes histogram data if present

`output_phi` serializes only real register PHIs. It writes the PHI tag, result SSA version, then for each argument writes the defining tree, source block index, and location/block data.

Back in `output_bb`, the statement loop optionally dumps GIMPLE text to `streamer_dump_file`, then emits the EH region record if `lookup_stmt_eh_lp_fn` returns a nonzero region. After statements end, it emits a null delimiter, writes PHIs except virtual `.MEM` PHIs, and terminates with another null.

## Dependencies
- includes `gimple-ssa.h` because it serializes SSA-based GIMPLE and PHI state
- writer/streaming framework: `gimple-streamer.h`, `tree-streamer.h`
- core IL and CFG traversal: `tree.h`, `gimple.h`, `gimple-iterator.h`
- EH/profile metadata: `tree-eh.h`, `value-prof.h`
- callgraph/function context: `cgraph.h`
- dumping/debugging: `gimple-pretty-print.h`
- backend/core GCC headers: `config.h`, `system.h`, `coretypes.h`, `backend.h`

## Integration points
- This is the serialization half of the GIMPLE streaming pair and must stay in lockstep with `gimple-streamer-in.cc`.
- Higher-level LTO or streaming code invokes `output_bb` through the declaration in `gimple-streamer.h`.
- The temporary `MEM_REF` wrapping is explicitly designed to cooperate with read-time unwrapping and prevailing-decl replacement during LTO.
- EH-region output and histogram output tie this file into GCC exception metadata and profile-guided optimization infrastructure.

## Risks
- Protocol drift with the reader is the main hazard; reordering fields, changing delimiters, or altering the `MEM_REF` wrapping contract would break round-trips.
- The temporary operand mutation around `stream_write_tree` relies on restoring the original base exactly; mistakes would mutate live IR during serialization.
- Skipping virtual `.MEM` PHIs is intentional because they are rebuilt later; if reconstruction rules change, the omission could become incorrect.
- Statement coverage is switch-based over `gimple_code`; new statement forms require explicit serialization support or the writer will become incomplete.

## Test/build signals
- `output_bb` is the explicit exported hook proving this file is part of the production GIMPLE/LTO writer path.
- `streamer_dump_file` support is a strong debugging/test signal because it allows textual inspection of emitted statements during streaming.
- The use of histogram and EH emission suggests round-trip tests should check not only syntax but also preserved metadata.
- No local tests are embedded; correctness depends on end-to-end streaming/LTO tests that serialize and re-read functions with PHIs, EH, globals, and profile counts.
