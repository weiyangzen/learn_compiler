# Research: sources/cmake/Utilities/cmlibuv/include/uv/tree.h

## Purpose
`uv/tree.h` is a macro library for generating red-black tree containers and operations. libuv uses it to avoid a separate generic container implementation in compiled source.

## Important APIs/Data Structures
- Structural macros: `RB_HEAD`, `RB_ENTRY`, `RB_LEFT`, `RB_RIGHT`, `RB_PARENT`, `RB_COLOR`, `RB_ROOT`, `RB_EMPTY`.
- Initialization and mutation helpers: `RB_INIT`, `RB_SET`, `RB_SET_BLACKRED`, `RB_ROTATE_LEFT`, `RB_ROTATE_RIGHT`.
- Code-generation macros: `RB_PROTOTYPE[_STATIC]` and `RB_GENERATE[_STATIC]`.
- Traversal helpers: `RB_MIN`, `RB_MAX`, `RB_NEXT`, `RB_PREV`, and the `RB_FOREACH*` family.

## Control Flow
- Users declare a tree head and entry field in their node type, then invoke prototype/generate macros with a comparator.
- Generated insertion and removal logic performs standard red-black rebalancing with rotations and recoloring.
- Search helpers implement exact match, nearest-greater-or-equal search, successor/predecessor traversal, and min/max lookup.
- Optional augmentation hooks are supported through `RB_AUGMENT`.

## Dependencies
- Uses GCC's `__attribute__((unused))` when available to quiet warnings on static inline-style generated functions.
- Otherwise self-contained and header-only.

## Integration Points
- `uv/unix.h` shows one consumer pattern directly in `UV_SIGNAL_PRIVATE_FIELDS`, where a red-black tree entry is effectively inlined for signal handle bookkeeping.
- Any libuv subsystem needing ordered lookup can generate a specialized tree without adding compiled object files.

## Risks
- Macro-generated code is powerful but difficult to debug, especially when node comparators are wrong.
- Because the header expands into concrete functions and field accesses, caller mistakes surface as opaque compile errors or balancing bugs.
- Layout assumptions are strict: node types must embed `RB_ENTRY` exactly as expected.

## Test/Build Signals
- Signal handling and any other tree-backed subsystems indirectly validate this header.
- Good coverage includes duplicate insert rejection, deletion of nodes with two children, and forward/reverse traversal correctness.
