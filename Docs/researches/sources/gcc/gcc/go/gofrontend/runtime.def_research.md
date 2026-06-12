# Research: sources/gcc/gcc/go/gofrontend/runtime.def

## Purpose
`runtime.def` is the declarative catalog of runtime and builtin helper functions known to the gccgo frontend. It centralizes each helper's symbolic code, linker-visible name, parameter type codes, and result type codes so other compilation units can generate enums, declaration tables, and call metadata from a single source of truth.

## Important APIs/Data Structures
- Helper macros for compact signatures:
  - `P0`..`P6` expand fixed-width six-slot parameter arrays.
  - `R0`..`R2` expand fixed-width two-slot result arrays.
  - `ABFT6` and `ABFT2` are the lower-level array constructors.
- `DEF_GO_RUNTIME(CODE, NAME, PARAMS, RESULTS)`: consumer-defined macro hook used by includers to turn each row into an enum constant or table entry.
- Runtime rows cover broad categories:
  - string conversion/comparison helpers,
  - slice/map/channel creation and access,
  - select/go/defer/panic/recover support,
  - interface conversion and equality helpers,
  - GC/write-barrier/memmove support,
  - print/println runtime helpers,
  - compiler builtins and intrinsics,
  - atomics,
  - panic helpers for bounds/slice errors,
  - unsafe slice checks.

## Control Flow
- This file does not execute logic directly; its control flow is via inclusion by other translation units with different definitions of `DEF_GO_RUNTIME`.
- In `runtime.h`, the rows become the `Runtime::Function` enum.
- In `runtime.cc`, the same rows become the `runtime_functions[]` descriptor table.
- The macro shape enforces a uniform, table-driven representation where every runtime helper carries:
  - one symbolic enum code,
  - one runtime or builtin symbol name,
  - up to six parameter type codes,
  - up to two result type codes.
- The file ends by undefining all helper macros so includers do not leak this preprocessor environment outward.

## Dependencies
- Depends on includers to predefine `DEF_GO_RUNTIME`.
- Signature type tokens depend on `Runtime_function_type` enumerators such as `RFT_POINTER`, `RFT_STRING`, `RFT_TYPE`, `RFT_BOOL`, etc., which are defined in `runtime.cc`.
- Semantic meaning depends on libgo runtime symbol names, GCC builtins like `__builtin_memcmp`, and atomic intrinsics like `__atomic_load_8`.

## Integration Points
- This file is the authoritative handshake between frontend lowering logic and runtime/builtin call emission.
- Any frontend pass that references `Runtime::Function` values or emits a runtime call is indirectly coupled to the rows here.
- New runtime helpers should be added here first so enum generation and descriptor generation stay synchronized automatically.
- Rows with `"runtime."` prefixes are consumed both as fully qualified names and, via `Runtime::name_to_code`, as unprefixed runtime names.

## Risks
- Because the table is declarative and reused in multiple contexts, a malformed row can break both enum layout and runtime descriptor generation.
- The comments and surrounding code imply no automatic verification against actual runtime implementations; stale names or signatures can compile cleanly until runtime integration fails.
- Fixed slot counts (max 6 params, max 2 results) are hardcoded by macro design and by `runtime.cc`; expanding beyond them requires coordinated structural changes.
- The table includes both libgo runtime symbols and compiler builtins/intrinsics, so naming or ABI mistakes can affect either frontend lowering or backend builtin binding.

## Test/Build Signals
- This file is validated indirectly by successful preprocessing/compilation of `runtime.h` and `runtime.cc`.
- Practical regression signals include tests that force use of diverse runtime rows: map access/assign/delete, channel send/receive/select, interface assertions, print builtins, atomics, memmove/memset, and bounds panic generation.
- A useful maintenance check would compare this table against runtime/libgo declarations, though no such automatic check is present in the source shown.
