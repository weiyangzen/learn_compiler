# Research: sources/gcc/gcc/gtm-builtins.def

## Purpose
This file is the declarative builtin catalog for GCC's transactional memory (GTM/ITM) runtime interface. It enumerates transaction control, memory operations, logging, store, and load builtins together with their function signatures and attribute sets.

## Important APIs/Data Structures
- Macro-driven definitions:
  - `DEF_TM_BUILTIN(...)` for concrete builtins with runtime name, function type descriptor, and attribute list.
  - `DEF_BUILTIN_STUB(...)` for target/backend-provided stubs that may or may not be available on a given platform.
- Functional groups:
  - transaction control: begin/commit/abort/mode change
  - transactional memory library calls: memcpy/memmove/memset, malloc/calloc/free
  - logging builtins
  - typed store builtins, including WAR/WAW variants
  - typed load builtins, including RAR/RAW/RFW variants
- Important ordering invariants documented in comments:
  - store builtins must be ordered `STORE`, `WAR`, `WAW`
  - `BUILT_IN_TM_STORE_1` is the first TM store builtin
  - `BUILT_IN_TM_STORE_WAW_LDOUBLE` is the last TM store
  - load builtins must be ordered `LOAD`, `RAR`, `RAW`, `RFW`
  - `BUILT_IN_TM_LOAD_RFW_LDOUBLE` is the last TM load and last builtin

## Control Flow
No runtime control flow exists here. Like other GCC `.def` files, this file is included by generator code that binds each macro invocation to enum creation, builtin registration tables, lookup predicates, and front-end/backend builtin handling.

## Dependencies
- Depends on inclusion sites defining `DEF_TM_BUILTIN`, `DEF_BUILTIN_STUB`, function-type macros like `BT_FN_*`, and attribute macros like `ATTR_TM_*`.
- Semantically tied to GCC's transactional memory lowering and to the external libitm runtime ABI names such as `_ITM_beginTransaction` and `_ITM_WU4`.

## Integration Points
- Central source of truth for TM builtin identity and ordering.
- Backend or target-specific code can fill in stub builtins such as `__builtin__ITM_WM128` when supported.
- Predicate code such as `BUILTIN_TM_LOAD_STORE_P` and related logic depends on the exact declared order, as the file comments state explicitly.

## Risks
- Ordering is semantically significant, not cosmetic. Reordering entries can silently break TM builtin classification logic.
- Runtime symbol names are ABI-facing; renaming them would break linkage against the ITM runtime.
- The mix of concrete builtins and stubs means target coverage can differ, so consumers must not assume every declared form is universally implemented.

## Test/Build Signals
- No direct tests in the file itself.
- Build-time consumers and TM regression tests elsewhere are expected to validate that builtin enums, predicates, and runtime lowering still align with these definitions.
- The extensive ordering comments are a strong maintenance signal that this table is easy to misuse if edited casually.
