# Research: sources/gcc/gcc/collect2-aix.h

## Purpose
`collect2-aix.h` declares the lightweight AIX archive/XCOFF compatibility layer used by `collect2` in cross environments. It packages the on-disk archive and symbol layouts, the internal normalized header/symbol/file types, and the public `ld*` APIs that mimic enough of native `ldfcn` behavior for constructor/destructor scanning.

## Important APIs/data structures
- Configuration gate: `CROSS_AIX_SUPPORT`.
- On-disk archive structures: `external_big_ar_filehdr` and `external_big_ar_member`.
- On-disk XCOFF structures: `external_filehdr_32`, `external_filehdr_64`, and `external_syment`.
- Internal normalized structures:
  - `internal_filehdr` for common header fields;
  - `internal_syment`/`SYMENT` for a unified symbol entry;
  - `internal_ldfile`/`LDFILE` for the open-file/mapped-object state.
- Constants/macros include archive magic and offset sizes, XCOFF magic values, COFF-style symbol constants (`C_EXT`, `N_UNDEF`, `N_TMASK`, `DT_FCN`, etc.), `HEADER(FILE)`, and API return codes `SUCCESS`/`FAILURE`.
- Public API declarations: `ldopen`, `ldgetname`, `ldtbread`, and `ldclose`.

## Control flow
- The header is primarily declarative. Its key behavioral contract is the `ld*` API surface plus the representation invariants documented on `LDFILE`: open file descriptor, mapped current object, archive `next_member`, and parsed file header.
- `HEADER(FILE)` exposes direct header access to `collect2.cc`, allowing the caller to apply COFF/XCOFF symbol-selection macros during scans.

## Dependencies
- Depends on GCC host types such as `HOST_WIDE_INT`, `offsetof`, and system types like `off_t`/`size_t`.
- Meant to be included only when target configuration permits the cross-AIX support path; otherwise the whole body is excluded.
- The API is designed to interoperate directly with `collect2.cc`'s COFF scanning macros and logic.

## Integration points
- `collect2.cc` includes this header unconditionally, then uses the declarations only when `CROSS_AIX_SUPPORT` and COFF scanning are active.
- The header replaces reliance on native `<ldfcn.h>` in cross-AIX builds by presenting a compatible-enough symbol/file abstraction to the rest of `collect2`.

## Risks
- The structures mirror binary file layouts, so even small declaration mistakes would break parsing or alignment assumptions.
- `SUCCESS`/`FAILURE` semantics are intentionally nonstandard in places like archive iteration; the contract must stay aligned with `collect2.cc`.
- Because this header exposes low-level layout details, future AIX format changes would likely require coordinated updates in both the header and implementation.

## Test/build signals
- Build success under cross-AIX configurations is the first signal that the compatibility path is wired correctly.
- Integration coverage should validate that `collect2.cc` can inspect symbols through the declared API without native system link-editor headers.
- The presence of explicit object/header constants here means mismatches often surface as runtime scan failures rather than type errors, so end-to-end object scanning is important.
