# Research: sources/gcc/gcc/rust/checks/errors/borrowck/rust-bir-free-region.h

## Purpose
This header defines the compiler-side representation of free regions used by the borrow-checker pipeline and provides a small binder that converts `TyTy::Region` metadata into concrete `FreeRegion` IDs.

## Important APIs/Data Structures
- `FreeRegion` is a lightweight comparable wrapper around a `size_t`.
- `FreeRegions` is a small vector-like container with iteration, indexing, `prepend`, `push_back`, and `to_string`.
- `STATIC_FREE_REGION` reserves region `0` for `'static`.
- `RegionBinder` owns allocation logic through `get_next_free_region()` and `bind_regions(...)`.

## Control Flow
- `bind_regions` walks a vector of `TyTy::Region` descriptors and maps each one to an existing parent region, `'static`, or a freshly allocated anonymous region.
- Early-bound regions reuse indices from a parent region list.
- Anonymous regions allocate fresh IDs monotonically.
- Named and other unsupported region forms currently abort through `rust_unreachable()` or `rust_sorry_at`.

## Dependencies
- Includes `rust-diagnostics.h` and `polonius/rust-polonius-ffi.h`.
- Consumes `TyTy::Region` classification helpers such as `is_early_bound`, `is_static`, `is_anonymous`, and `get_index`.

## Integration Points
- `PlaceDB` keeps a `next_free_region` counter and exposes it to later phases.
- `FactCollector` embeds a `RegionBinder` to produce fresh call-site and user-type regions.
- `BIR::Function::universal_regions` uses `FreeRegions` as its external storage type.

## Risks
- Named regions are explicitly unimplemented.
- Region allocation is side-effectful and depends on correct caller ownership of the shared `next_free_region`.
- `to_string()` is debugging-oriented and not structured output.

## Test/Build Signals
- No dedicated self-tests appear in this file.
- Fail-fast diagnostics (`rust_sorry_at`, `rust_unreachable`) act as development-time signals when unsupported region forms reach borrow checking.
