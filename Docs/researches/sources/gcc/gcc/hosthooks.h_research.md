# Research: sources/gcc/gcc/hosthooks.h

## Purpose
Declares the host-side hook table used by GCC for services that vary by build host, especially around precompiled-header memory mapping and signal setup.

## Important APIs/data structures
- `struct host_hooks` fields:
  - `extra_signals`
  - `gt_pch_get_address`
  - `gt_pch_use_address`
  - `gt_pch_alloc_granularity`
- External instance declaration: `extern const struct host_hooks host_hooks;`

## Control flow
This header defines the callback contract only. GCC code consults `host_hooks` to pick host-specific implementations at runtime without hardwiring platform conditionals into every caller.

## Dependencies
- Requires `size_t` and file-descriptor related types to be available from includers/system headers.

## Integration points
- Paired with `hosthooks-def.h` and `host-default.cc`.
- Used by PCH infrastructure to find or reuse preferred virtual-memory addresses and to learn allocation granularity.

## Risks
- The comment explicitly warns that adding fields requires updating `hosthooks-def.h`; failing to do so breaks initialization order.
- Callback contracts use raw integers and references for low-level memory mapping semantics, so cross-platform behavior depends on strict implementation agreement.

## Test/build signals
- No direct tests.
- The struct definition is validated indirectly by compilation of `host-default.cc` and any host-specific overrides.
