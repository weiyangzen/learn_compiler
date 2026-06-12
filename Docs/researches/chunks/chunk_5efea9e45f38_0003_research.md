# Chunk Research: chunk_5efea9e45f38_0003

Source: `sources/gcc/libcpp/uname2c.h`  
Line range: 7039-10581

## Scope

This chunk is a middle slice of the generated `static const unsigned char uname2c_tree[221210]` initializer. The array declaration starts at line 872 and closes at line 19307, so this range contributes 42,516 byte literals at array indexes 73,992 through 116,507.

The chunk is data only. It contains no C declarations, functions, macros, type definitions, or comments. Line 7039 starts with `0xff`, a sentinel byte used by the radix-tree encoding, and line 10581 ends with more comma-separated bytes; neither boundary is a source-level semantic boundary.

## APIs And Data Shape

The API surface exposed by this chunk is the generated table symbol `uname2c_tree`, which is included by `charset.cc` through `#include "uname2c.h"` and consumed by `_cpp_uname2c`. The table maps Unicode character names and selected aliases to `cppchar_t` codepoints.

The byte format is defined in `makeuname2c.cc`. Each radix-tree node encodes:

- A key fragment, either as a one-byte inline key (`0x80 + key[0] - ' '`) or as a length plus two-byte offset into `uname2c_dict`.
- A `0x40` flag on the first byte when the node has an associated codepoint.
- Three codepoint bytes when present; the third codepoint byte also carries child and sibling flags.
- A ULEB128 relative offset to the first child when the node has children.
- `0xff` as a no-more-siblings marker for nodes without a value and without following siblings.

The visible bytes include all of these forms: inline single-character key bytes such as `0xa1`-style entries, dictionary-offset entries such as `0x45, 0x0c, 0x03`, packed codepoints such as `0x5d, 0xd1, 0x01`, child offsets such as `0x80, 0x01`, and explicit `0xff` sentinels.

## Control Flow

There is no executable control flow in this chunk. Runtime traversal is supplied by `_cpp_uname2c` in `charset.cc`.

At lookup time, `_cpp_uname2c(name, len, uname2c_tree, data)` walks sibling nodes from the current pointer. For each node, it decodes the key fragment, optional codepoint, optional child offset, and no-sibling state. It compares the requested name prefix against the node key, recurses or descends into the child pointer when the key matches and more input remains, returns the codepoint on a complete match, and advances through sibling records until `no_sibling` or a `0xff` terminator ends the list.

When `data == NULL`, matching uses direct `memcmp`. When `data != NULL`, the same table supports Unicode UAX44-LM2 loose matching by ignoring spaces and selected medial hyphens in key fragments while building a canonical output name.

## State And Invariants

This chunk represents immutable generated state. Its bytes must remain in the exact order produced by `makeuname2c.cc`, because child references are relative byte offsets into this same array and sibling traversal depends on compact record boundaries.

Important invariants visible from this range and the generator/decoder contract:

- The initializer is formatted as 12 byte literals per line by `write_tree`.
- Byte values are unsigned `0x00` through `0xff`; high bits are structural flags, not signed data.
- The chunk has no local metadata that can be used to resynchronize after corruption.
- `0xff` is meaningful only in the correct parser state; arbitrary byte-level searching is not a safe way to identify node boundaries.
- Codepoints in the surrogate-like `0xd800` range are not literal Unicode scalar values here; they are generated-name markers that dispatch to `uname2c_generated` and `uname2c_pairs`.

## Dependencies

Direct dependencies and consumers:

- `sources/gcc/libcpp/charset.cc` includes `uname2c.h` and calls `_cpp_uname2c` with `uname2c_tree` for named universal character lookups.
- `_cpp_uname2c_uax44_lm2` in `charset.cc` reuses the same tree for loose Unicode-name matching and canonical-name reconstruction.
- `sources/gcc/libcpp/makeuname2c.cc` is the authoritative generator and documents the packed radix-tree format.
- `uname2c_dict`, defined earlier in `uname2c.h`, stores multi-character key fragments referenced by two-byte offsets in this chunk.
- `uname2c_pairs` and `uname2c_generated`, defined after the tree in `uname2c.h`, interpret generated-name marker codepoints for Hangul syllables and ideograph-style hexadecimal ranges.
- Unicode input data (`UnicodeData.txt` and `NameAliases.txt`) is the upstream source for the generated table.

## Risks

The main risk is treating these literals as independent values. A one-byte edit can invalidate a key length, dictionary offset, codepoint flag, child ULEB128 offset, or sibling terminator, causing wrong name resolutions or out-of-bounds traversal in `_cpp_uname2c`.

Because child offsets are relative to positions in `uname2c_tree`, inserting or deleting bytes in this chunk would corrupt references both inside this range and from nodes in other chunks. Even formatting-preserving value changes can redirect traversal to unrelated nodes.

Manual changes are also likely to be lost or contradicted by regeneration. Correct maintenance should update Unicode inputs or `makeuname2c.cc`, then regenerate the whole header consistently.

## Unresolved Cross-Chunk References

This chunk starts and ends inside `uname2c_tree`, so node lists and child subtrees may begin before line 7039 or continue after line 10581. The leading `0xff` belongs to traversal state established before this chunk, and the final bytes on line 10581 continue into later tree records.

The report cannot map visible records back to concrete Unicode names without decoding against the full `uname2c_tree` plus `uname2c_dict`. It also relies on later chunks for the closing bytes of the tree and for the generated-name helper arrays.
