# Research: sources/gcc/gcc/streamer-hooks.h

## Purpose
`streamer-hooks.h` defines the callback contract that lets GCC's generic streaming code delegate tree-node and source-location serialization details to a specific streamer implementation, such as LTO or other tree-stream consumers.

## Important APIs/Data Structures
- `struct streamer_hooks` contains five function pointers:
- `write_tree(output_block *, tree, bool, bool)` for tree emission.
- `read_tree(lto_input_block *, data_in *)` for tree reconstruction.
- `input_location(location_t *, bitpack_d *, data_in *)` for reading locations.
- `output_location(output_block *, bitpack_d *, location_t)` for writing locations.
- `output_location_and_block(output_block *, bitpack_d *, location_t)` for writing both locus and block information.
- Convenience macros `stream_write_tree`, `stream_write_tree_shallow_non_ref`, `stream_read_tree`, `stream_input_location`, `stream_output_location`, and `stream_output_location_and_block` abstract direct access to the hook table.
- `extern struct streamer_hooks streamer_hooks` and `streamer_hooks_init()` expose the global state and reset routine.

## Control Flow
- The header implies an install-then-use model: initialize the hook table, assign required callbacks, then invoke generic stream routines which call the wrapper macros.
- The two boolean parameters on `write_tree` distinguish sibling-reference handling from the handling of the current tree itself, so the hook implementer controls reference semantics.

## Dependencies
- Uses forward declarations for `output_block`, `lto_input_block`, and `data_in` to avoid dragging in large streaming headers.
- Assumes GCC core types like `tree`, `location_t`, and `bitpack_d` are already visible to includers.

## Integration Points
- Any generic tree-streaming routine can include this header and remain independent of the concrete streaming backend.
- Streamer-specific subsystems install their own hook implementations while reusing the same generic call sites through macros.

## Risks
- Hooks marked as required in the comments are not enforced by the type system. Missing assignments become runtime failures.
- The macro layer hides the global indirection, which is convenient but makes sequencing and ownership of installed hooks easy to overlook.
- Different streamers may define different reference policies, so callers must respect the documented boolean semantics rather than assuming default behavior.

## Test/Build Signals
- Signature compatibility is enforced at compile time for hook installers.
- Runtime streaming tests exercise the contract indirectly by routing all tree/location I/O through these callbacks.
