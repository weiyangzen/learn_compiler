# Research: sources/gcc/gcc/context.cc

## Purpose

`context.cc` provides the runtime implementation of GCC's `gcc::context` holder and defines the global singleton pointer `g`. Its role is to centralize construction and teardown of a compiler-state context containing pass management, dump infrastructure, and publish/subscribe channels, while also handling a low-level MPFR cache cleanup step during destruction.

## Important APIs/data structures

- Global singleton:
  - `gcc::context *g;` is the externally visible process-global pointer declared in `context.h`.
- `gcc::context` constructor:
  - Initializes `m_passes` to `NULL`.
  - Allocates `m_dumps` with `new gcc::dump_manager ()`.
  - Allocates `m_channels` with `new gcc::compiler_channels ()`.
  - Sets public state flag `have_offload = false`.
- `gcc::context` destructor:
  - Deletes `m_passes`, `m_dumps`, and `m_channels`.
  - Calls `mpfr_free_cache ()` to release MPFR caches and avoid leak reports.
- Included dependency types:
  - `pass_manager` from `pass_manager.h`.
  - `dump_manager` from `dumpfile.h`.
  - `compiler_channels` from `channels.h`.
  - MPFR cache API via `realmpfr.h`.

## Control flow

1. Translation-unit initialization exposes the definition of the process-global `g`, but does not instantiate a `context` on its own.
2. When some higher-level startup path constructs `gcc::context`, the constructor eagerly allocates dump management and event channels, while leaving pass management unset until later through `set_passes`.
3. The constructor also initializes `have_offload` to `false`, giving a known default for offloading-related symbol streaming state.
4. On teardown, the destructor deletes owned subobjects in a fixed order: passes first, then dumps, then channels.
5. After object deletion, `mpfr_free_cache ()` flushes cached MPFR allocations so external leak checkers do not report retained numerical-library memory.

## Dependencies

- Internal GCC infrastructure:
  - `config.h`, `system.h`, `coretypes.h`, and `context.h`.
  - `pass_manager.h` for the pass subsystem.
  - `dumpfile.h` for dump output management.
  - `channels.h` for compiler event channels.
- Numeric runtime support:
  - `realmpfr.h` supplies `mpfr_free_cache`.
- Assertion and type infrastructure are not used directly in this file's bodies, but are pulled indirectly through included GCC headers.

## Integration points

- Implements the class contract declared in `context.h`; users of `gcc::context` rely on this file for allocation and destruction semantics.
- Provides the backing storage for the global `g` pointer used across GCC as shorthand for the active compiler context.
- Hands ownership of `pass_manager` lifecycle to the context object, which pairs with `context.h`'s `set_passes`/`get_passes` interface.
- Ensures dump and channel subsystems are always available immediately after context construction, so callers of `get_dumps()` and `get_channels()` can assume non-null backing after a valid context exists.
- Interacts with MPFR-backed numeric support at teardown to keep tool-assisted memory diagnostics clean.

## Risks

- Ownership is manual and raw-pointer based. Double ownership or external deletion of `m_passes`, `m_dumps`, or `m_channels` would cause teardown hazards.
- `m_passes` is initialized to null and created elsewhere, so callers must respect the initialization protocol enforced in `context.h`; otherwise `get_passes()` assertions will fire.
- The file assumes a singleton-style lifecycle around `g`, but it does not enforce initialization order or thread-safety.
- MPFR cache cleanup in the destructor is process-global in effect; multiple contexts or unusual teardown ordering could make that assumption more delicate.

## Test/build signals

- Build signals:
  - Successful compilation requires the expected internal GCC headers plus MPFR-related declarations from `realmpfr.h`.
  - Link success depends on the availability of `mpfr_free_cache` in the configured numeric libraries.
- Runtime signals:
  - Context creation should leave dump and channel managers immediately usable.
  - Shutdown under leak checkers should not retain MPFR cache allocations if destruction runs correctly.
  - Crashes or assertions around pass access usually indicate that `set_passes` was not called before `get_passes` usage elsewhere.
