# Research: sources/gcc/gcc/cobol/structs.h

## Purpose
`structs.h` is the public declaration header for the runtime-structure codegen bridge implemented in `structs.cc`. It exposes helper functions for retrieving or assigning named struct members through GCC trees and publishes the global type-node handles that other compiler components use when generating code against libgcobol-compatible structs.

## Important APIs and Data Structures
- `var_decl_node_p_of(cbl_field_t *var)` returns a pointer-valued tree for a field declaration node.
- Member access overloads:
  - `member(tree var, const char *member_name)`
  - `member(cbl_field_t *var, const char *member_name)`
  - `member(cbl_refer_t refer, const char *member_name)`
  - `member(cbl_file_t *var, const char *member_name)`
  - `member2(tree var, const char *member_name, const char *submember)`
- Assignment helpers:
  - `member(tree var, const char *member_name, int value)`
  - `member(tree var, const char *member_name, tree value)`
  - `member(cbl_field_t *var, const char *member_name, tree value)`
  - `member2(...)` overloads for nested assignments
  - `member3(...)` for three-level nested assignments
- Exported GC-managed tree nodes:
  - `cblc_field_type_node`, `cblc_field_p_type_node`, `cblc_field_pp_type_node`
  - `cblc_file_type_node`, `cblc_file_p_type_node`
  - `cblc_goto_type_node`, `cblc_referlet_type_node`, `cblc_refer_type_node`
- `create_our_type_nodes()` initializes those shared nodes.

## Control Flow
This header does not implement logic; its control contribution is API shape:
- Consumers are expected to call `create_our_type_nodes()` before using the exported type nodes.
- Callers then use the `member*` helpers as a small DSL for building struct-field tree accesses and assignments.
- The `GTY(())` annotations indicate that the exported tree globals participate in GCC’s garbage collection, so consumers can safely retain them across GC boundaries.

## Dependencies
- Requires prior visibility of GCC `tree` and COBOL semantic types like `cbl_field_t`, `cbl_file_t`, and `cbl_refer_t`.
- Depends on GCC’s `GTY` annotation machinery for the exported global tree nodes.
- Coupled directly to the implementation in `structs.cc` and indirectly to any codegen or tracing code that uses runtime struct member names.

## Integration Points
- Included by code-generation and trace-instrumentation code that needs stable access to runtime field/file/refer struct layouts.
- Supports `show_parse.h` trace macros and any parser/codegen routines that synthesize runtime assignments through named members.
- The type-node globals form shared state across translation units in the COBOL front end, so this header is part of the compiler’s internal ABI.

## Risks
- The declaration set and implementation are not obviously in perfect sync: the visible implementation in `structs.cc` does not show the `member(cbl_refer_t, ...)` overload, and `cblc_goto_type_node` is declared even though visible initialization coverage is absent.
- There is a duplicate declaration of `member2(tree, const char*, const char*, int value)`, which suggests low-friction header drift.
- Because the API is stringly typed on member names, callers get little compile-time protection against misspelled or stale runtime field names.

## Test/Build Signals
- Build signals: mismatches between this header and `structs.cc` should surface as link errors or unresolved references.
- A useful compile-time test is inclusion from translation units that only have forward declarations of semantic types plus GCC tree headers, since that mirrors intended use.
- Runtime/codegen tests should exercise representative `member`, `member2`, and `member3` callsites to confirm the declared overload set is sufficient and correctly linked.
