# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/patricia.ml

## Purpose
This module implements Patricia trees over integer keys, with both little-endian and big-endian bit traversal strategies. It supplies integer-keyed maps plus a sibling `Domain` set implementation, then exposes concrete `Little` and `Big` instantiations.

## Important APIs/Data Structures
- `Endianness.S` defines `branching_bit`, `mask`, and `shorter`, which parameterize almost all tree logic.
- `type 'a t = Empty | Leaf of int * 'a | Branch of int * X.mask * 'a t * 'a t` is the core map representation.
- Map-facing operations include `empty`, `find`/`lookup`, `mem`, `add`, `remove`, `lookup_and_remove`, `fine_union`, `iter`, `fold`, `map`, `endo_map`, `filter`, `compare`, `domain`, `lift`, and `corestrict`.
- `module Domain` mirrors the same Patricia encoding for sets with `union`, `inter`, `disjoint`, `subset`, iterators, and comparison.

## Control Flow
- `join` computes a branching bit from two disagreeing prefixes and creates the smallest branch node that can separate them.
- Lookup and membership descend by testing `(key land mask) = 0`, intentionally skipping prefix validation at intermediate branches and detecting misses at leaves.
- Insertion uses `basic_add`; it either updates a matching leaf, descends under a matching prefix, or joins incompatible prefixes. The `Unchanged` exception is an optimization for structural sharing.
- Union/intersection/subset/disjoint use recursive shape comparisons: equal prefixes recurse pairwise, containing prefixes recurse into one side, and disagreeing prefixes terminate quickly.
- `domain`, `lift`, and `corestrict` connect map and set representations without rebuilding through lists.

## Dependencies
- The implementation depends on `GMap.S` only through the exported instantiations in the interface.
- It uses `Stdcompat.compare` for stable comparison helpers.
- Internally it is otherwise self-contained and algorithmic.

## Integration Points
- This is a reusable persistent collection module for integer-indexed compiler structures.
- The `Domain` set makes it practical to derive key sets from maps and then apply set algebra back onto maps via `corestrict`/`lift`.
- The two endianness instantiations allow other Menhir code to choose between traversal orders without changing collection consumers.

## Risks
- Several APIs assume representation invariants: prefixes must be normalized with `X.mask`, and `Branch` nodes should not contain empty children after smart-constructor paths.
- `lookup`, `remove`, and some iterators rely on structural assumptions and use `assert false` or exceptions on impossible states.
- Prefix checking is deferred during lookup for speed; if invariants were broken elsewhere, misses could surface late and be harder to localize.

## Test/Build Signals
- The file contains numerous sanity assertions around prefix equality, ordering, and impossible mixed shapes in `iter2`, `compare`, and subset logic.
- The dual implementation of maps and sets, plus structural-sharing fast paths, suggests this module is performance-sensitive infrastructure rather than a leaf utility.
- No standalone test hooks are present; confidence comes from invariants and widespread use by higher layers.
