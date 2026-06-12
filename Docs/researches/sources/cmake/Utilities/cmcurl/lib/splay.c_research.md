# Research: sources/cmake/Utilities/cmcurl/lib/splay.c

## Purpose
Implements curl's splay tree for time-keyed scheduling and retrieval, including support for multiple nodes with identical keys via an auxiliary circular linked list.

## Important APIs/Data Structures
- `Curl_splay()` performs the top-down splay operation around a target key.
- `Curl_splayinsert()` inserts a node and merges same-key nodes into a circular `samen`/`samep` list.
- `Curl_splaygetbest()` returns the smallest node not larger than the query time.
- `Curl_splayremove()` removes either a root node or a same-key subnode.
- `Curl_splayset()` and `Curl_splayget()` attach an opaque payload to `struct Curl_tree`.

## Control Flow
- Core tree restructuring happens in `Curl_splay()` through repeated rotations and partitioning into temporary left/right trees.
- Insert first splays around the new key, then either attaches the node as the new root or appends it into the same-key ring.
- Best-fit lookup splays to the minimum key, checks whether it is due, and then either detaches a same-key sibling or removes the root.
- Remove has distinct branches for subnodes versus true tree roots and includes checks to detect double-removal or missing nodes.

## Dependencies
- Only depends on `splay.h` and the time-difference helper `curlx_ptimediff_us`.
- Uses `DEBUGASSERT` heavily to defend tree invariants in debug builds.

## Integration Points
- Intended for timer/event scheduling elsewhere in curl, with `struct curltime` as the ordering key.
- The payload field lets callers associate arbitrary timer-owned objects without the splay code understanding them.

## Risks
- Same-key support is subtle: tree invariants span both binary-tree links and the circular identical-key list.
- `Curl_splayremove()` must distinguish node identity, not just equal keys, to avoid removing the wrong node after repeated operations.
- Pointer corruption in `samen`/`samep` chains would be hard to diagnose because equal-key nodes reuse root metadata during replacement.

## Test/Build Signals
- `@unittest: 1309` is documented on both `Curl_splayinsert()` and `Curl_splayremove()`, indicating dedicated unit-test coverage exists elsewhere.
- No compile-time feature guards are present; this is always-built utility code.
