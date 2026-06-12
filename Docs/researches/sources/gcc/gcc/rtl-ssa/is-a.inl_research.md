# Research: sources/gcc/gcc/rtl-ssa/is-a.inl

## Purpose
- Adds GCC `is_a`/`dyn_cast` support for the RTL SSA class hierarchy where runtime distinction is encoded by enum tags or node payload variants rather than C++ RTTI.

## Important APIs/Data Structures
- `is_a_helper<rtl_ssa::def_info *>`: recognizes `SET`, `PHI`, or `CLOBBER` accesses.
- `is_a_helper<rtl_ssa::clobber_info *>`, `use_info *`, `set_info *`, and `phi_info *>`: discriminate `access_info` objects by `access_kind`.
- `is_a_helper<rtl_ssa::set_node *>` and `clobber_group *>`: discriminate `def_node` objects by whether they wrap a set or clobber range.

## Control Flow
- Each specialization is a single predicate used by generic casting helpers elsewhere in GCC.
- Access-based casts dispatch on `access_info::kind()`.
- Def-node casts dispatch on `def_node::contains_set()` and `contains_clobber()`.

## Dependencies
- Depends on `access_kind`, `access_info`, `def_node`, `set_node`, and `clobber_group`.
- Integrates with GCC’s generic `is_a_helper` and `static_is_a_helper` framework.

## Integration Points
- This file is what makes the rest of the RTL SSA code readable with `is_a`, `as_a`, `dyn_cast`, and `safe_dyn_cast` instead of manual `kind()` checks everywhere.
- `blocks.cc`, `insns.cc`, `changes.cc`, and `internals.inl` all visibly rely on these cast helpers.

## Risks
- The predicates are simple but foundational; if `access_kind` semantics or `def_node` payload rules ever change, stale helpers would silently mis-cast objects across the subsystem.
- There is no richer validation here beyond the predicate itself, so misuse tends to surface later as invariant failures rather than at the cast site.

## Test/Build Signals
- The integration signal is broad because many other listed files use `is_a`-style casts in hot paths and assertions.
- Build failures or runtime assertion failures after hierarchy changes would likely expose drift here quickly.
