# Research: sources/gcc/gcc/target-globals.h

## Purpose

`target-globals.h` declares the shared container and pointer interface for GCC's switchable target state. It exposes the current `this_target_*` pointers, defines the `target_globals` aggregate that stores one complete target snapshot, and provides the inline restore routine used to swap active target state.

## Important APIs/data structures

- The `this_target_*` extern pointers declared under `SWITCHABLE_TARGET`, covering target flag state, registers, RTL state, recognizer state, hard-register state, ABI data, reload, expmed, optabs, libfuncs, loop state, IRA, builtins, GCSE, BB reorder, lower-subreg, and constraints.
- `class GTY(()) target_globals`, whose fields mirror the `this_target_*` pointer set. Several fields are marked `GTY((skip))`, indicating that GCC's garbage collector should not trace them directly.
- `default_target_globals`, the externally visible default snapshot instance.
- Public snapshot APIs `save_target_globals()` and `save_target_globals_default_opts()`.
- Inline `restore_target_globals(target_globals *g)`, which bulk-assigns every `this_target_*` pointer from a snapshot.

## Control flow

The header itself is declarative. Its only executable logic is the inline `restore_target_globals` function, which performs a straightforward field-by-field pointer install from a supplied snapshot into the active `this_target_*` globals. The rest of the file gates declarations on `SWITCHABLE_TARGET` so non-switchable builds do not expose the dynamic target-switching surface.

## Dependencies

- Depends on prior declarations of all target state classes and structs referenced by pointer.
- Uses GCC GC metadata via `GTY(())` and `GTY((skip))`, so it participates in gengtype-managed type description generation.
- Paired closely with `target-globals.cc`, which provides storage and behavior for the declarations here.

## Integration points

- Backend code that needs access to current target state uses the `this_target_*` globals declared here.
- Target-switching infrastructure consumes `restore_target_globals` as the primitive that retargets the rest of the backend.
- Garbage-collection/type-generation tooling reads the `GTY` annotations from this header to understand ownership boundaries.

## Risks

- The class layout and the `restore_target_globals` assignments must stay in exact sync with the pointer declarations and the implementation file; drift would silently miswire target state.
- `GTY((skip))` fields are intentionally excluded from GC tracing, so ownership must be handled manually and consistently elsewhere.
- Because the interface exposes raw mutable global pointers, accidental use outside guarded target-switching contexts can create hard-to-trace state corruption.

## Test/build signals

- Header-only breakage here tends to appear as widespread compile failures because many backend files rely on the `this_target_*` declarations.
- Gengtype or GC metadata generation is an indirect validation signal for the `GTY` annotations.
- Switchable-target runtime tests provide the main functional signal that the declared snapshot shape matches the implementation in `target-globals.cc`.
