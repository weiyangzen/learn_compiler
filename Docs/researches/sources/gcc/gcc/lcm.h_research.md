# Research: sources/gcc/gcc/lcm.h

## Purpose
`lcm.h` declares the public interface for GCC's generic lazy code motion support implemented in `lcm.cc`. It exposes the entrypoints that optimization passes use to compute availability, anticipatability, and edge/block insertion-deletion maps for normal and reverse LCM formulations.

## Important APIs and Data Structures
- `pre_edge_lcm_avs(int, sbitmap *, sbitmap *, sbitmap *, sbitmap *, sbitmap *, sbitmap *, sbitmap **, sbitmap **)`
  returns an `edge_list *` and fills caller-supplied availability vectors along with insertion/deletion maps.
- `pre_edge_lcm(int, sbitmap *, sbitmap *, sbitmap *, sbitmap *, sbitmap **, sbitmap **)`
  is a wrapper that allocates temporary availability vectors internally.
- `compute_available(sbitmap *, sbitmap *, sbitmap *, sbitmap *)`
  computes global availability from `avloc` and `kill`.
- `pre_edge_rev_lcm(int, sbitmap *, sbitmap *, sbitmap *, sbitmap *, sbitmap **, sbitmap **)`
  exposes the reverse-LCM variant.
- `compute_antinout_edge(sbitmap *, sbitmap *, sbitmap *, sbitmap *)`
  computes block-entry/block-exit anticipatability.
- `compute_earliest(struct edge_list *, int, sbitmap *, sbitmap *, sbitmap *, sbitmap *, sbitmap *)`
  derives edge earliestness from anticipatability, availability, and kill sets.
- Main data structures are opaque here: `edge_list` and `sbitmap`.

## Control Flow
This header does not implement logic; it defines the callable surface. Typical client flow inferred from the API shape is:
1. Build local-property bitmaps for expressions per block.
2. Call either `pre_edge_lcm_avs` or `pre_edge_lcm` for standard placement, or `pre_edge_rev_lcm` for reverse placement.
3. Use the returned `edge_list` plus the filled `insert` and `del` bitmaps to drive CFG or instruction motion transformations.

## Dependencies
- Depends on prior declarations of `edge_list` and `sbitmap`, supplied by broader GCC headers.
- Used together with CFG and bitmap infrastructure in `lcm.cc` and in consuming optimization passes.

## Integration Points
- Serves as the narrow contract between the generic LCM engine and client optimizations.
- The split between `pre_edge_lcm_avs` and `pre_edge_lcm` lets some clients keep `avin`/`avout` for follow-on reasoning while simpler users get a convenience wrapper.

## Risks
- The API is positional and bitmap-heavy, making call sites easy to misuse if the meaning of each vector is not tracked carefully.
- Ownership is implicit: callers receive allocated `edge_list` and bitmap vectors through out-parameters, so mismatched allocation/free conventions are a potential integration hazard.
- The header provides no type-safe wrappers or comments about dimensions, so callers must align block and edge counts correctly.

## Test/Build Signals
- Header-level signals are compile-time only: signature mismatches or missing declarations show up immediately.
- Runtime validation depends on consumers checking the resulting insertion/deletion maps, usually through optimization dumps or pass-specific regression tests.
