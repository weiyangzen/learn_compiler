# Research: sources/gcc/gcc/config/host-openbsd.cc

## Purpose
This file implements OpenBSD host hooks for GCC PCH address management. It chooses a likely free virtual address and uses anonymous-memory fallback when the file cannot be mapped exactly where GCC wants it.

## Important APIs/data structures
The main functions are `openbsd_gt_pch_get_address` and `openbsd_gt_pch_use_address`. `TRY_EMPTY_VM_SPACE` is specialized for `amd64`, `hppa`, and `i386`, and the file exports `const struct host_hooks host_hooks = HOST_HOOKS_INITIALIZER`.

## Control flow
The get-address helper performs a private file mapping, then unmaps it and returns the base if successful. The use-address helper attempts a private mapping at the requested `base`, accepts exact success, and otherwise falls back to anonymous mapping and returns `0` to request manual population by the caller. `size == 0` again acts as the no-load case.

## Dependencies
Dependencies are the generic GCC host-hook layer plus OpenBSD support for `mmap`, `munmap`, and `MAP_ANONYMOUS`.

## Integration points
The file plugs into GCC’s PCH subsystem through the host-hook macros and final `host_hooks` object. It follows the same result-code protocol used by other BSD host implementations.

## Risks
Like the FreeBSD version, this implementation assumes that a simple preferred-address heuristic is adequate. OpenBSD VM layout or hardening changes could reduce mapping stability, and anonymous fallback relies on the caller correctly handling the `0` return path.

## Test/build signals
Build signals are successful linkage of the `host_hooks` object and no missing hook references. Runtime signals are successful PCH create/load tests on the supported OpenBSD architectures, particularly cases that exercise both direct and fallback paths.
