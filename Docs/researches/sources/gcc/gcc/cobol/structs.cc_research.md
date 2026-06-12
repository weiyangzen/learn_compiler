# Research: sources/gcc/gcc/cobol/structs.cc

## Purpose
`structs.cc` defines the GCC tree type declarations that mirror selected libgcobol runtime structures and provides small helper routines for reading and writing their members during code generation. It is a narrow bridge between semantic COBOL objects (`cbl_field_t`, `cbl_file_t`) and the generated runtime-facing `cblc_*` structs used by emitted code.

## Important APIs and Data Structures
- Address/member helpers:
  - `var_decl_node_p_of(cbl_field_t*)` returns the address of a field’s `var_decl_node` or `null_pointer_node`.
  - `member(...)` overloads fetch a struct field reference from a `tree`, `cbl_field_t*`, or `cbl_file_t*`.
  - `member(...)` assignment overloads write integer or `tree` values into struct members.
  - `member2(...)` and `member3(...)` descend nested struct members and optionally assign values.
- Exported type nodes:
  - `cblc_field_type_node`, `cblc_field_p_type_node`, `cblc_field_pp_type_node`
  - `cblc_file_type_node`, `cblc_file_p_type_node`
  - `cblc_goto_type_node`, `cblc_referlet_type_node`, `cblc_refer_type_node`
  These are shared globals used by later codegen passes.
- Type-construction routines:
  - `create_cblc_field_t()` builds the runtime field struct declaration with members such as `data`, `capacity`, `offset`, `name`, `picture`, `parent`, `attr`, `type`, `digits`, `rdigits`, `encoding`, and `alphabet`.
  - `create_cblc_file_t()` builds the runtime file struct declaration with file identity, record area, key metadata, statuses, delimiter, flags, and encoding/alphabet information.
  - `create_referlet_t()` and `create_refer_t()` build small field-reference carrier structs.
- `create_our_type_nodes()` performs one-time initialization of the exported type nodes and their pointer types.

## Control Flow
The file is mostly declarative:
- Callers first invoke `create_our_type_nodes()`.
- On the first call, a local `just_once` guard constructs each struct type declaration in dependency order: field type, field pointers, file type, file pointer, referlet type, and refer type.
- After initialization, other codegen code uses `member(...)`, `member2(...)`, and `member3(...)` to synthesize tree expressions that load or store struct members in emitted code.

The helper routines are intentionally thin wrappers over lower-level Generic builders:
- `member(tree, name)` returns `gg_struct_field_ref(...)`.
- assignment overloads immediately wrap that reference in `gg_assign(...)`.
- nested-member helpers build intermediate references level by level.

## Dependencies
- GCC internal tree infrastructure: `tree`, `build_pointer_type`, `NULL_TREE`, integer type nodes like `INT`, `SIZE_T`, `CHAR_P`, `VOID_P`, `FILE_P`.
- Code-generation helper layer: `gg_get_structure_type_decl`, `gg_struct_field_ref`, `gg_assign`, `gg_get_address_of`.
- COBOL front-end semantic types: `cbl_field_t`, `cbl_file_t`.
- Runtime headers for layout agreement: `../../libgcobol/ec.h`, `../../libgcobol/common-defs.h`.
- Front-end support headers: `util.h`, `cbldiag.h`, `symbols.h`, `gengen.h`.

## Integration Points
- This file is the contract point between compiler-emitted GCC trees and libgcobol runtime data layouts. Any codegen that wants to access runtime field/file objects by member name relies on these type nodes and helper wrappers.
- `show_parse.h` trace macros use `member(...)` heavily to introspect runtime structures in generated trace code.
- Semantic objects like `cbl_field_t` and `cbl_file_t` must already carry valid `var_decl_node` pointers when passed to the overloads that dereference them.
- The member-name strings hard-code layout expectations; they must match the runtime library’s struct definitions exactly.

## Risks
- Layout drift between the comments/runtime library and the declared member sequence would generate structurally incorrect code with no type-safe protection.
- `create_our_type_nodes()` uses a one-time static guard and is not thread-safe.
- `structs.h` declares `member(cbl_refer_t refer, const char *member_name)`, but the visible implementation file does not define that overload; users must rely on another TU or risk link failures.
- `structs.h` also duplicates one `member2(..., int value)` declaration, which is harmless but a maintenance smell.
- `cblc_goto_type_node` is exported here but not initialized in the visible implementation, suggesting either dead state or initialization elsewhere.

## Test/Build Signals
- Build signals: this file should fail loudly if GCC tree helper signatures or primitive type nodes change.
- Good validation targets include codegen smoke tests that touch field member reads/writes, file I/O support, and trace macros that access nested runtime members.
- ABI-sensitive tests should compare emitted behavior against libgcobol runtime expectations for field metadata, file key arrays, and refer structs.
- Initialization tests should ensure repeated `create_our_type_nodes()` calls are harmless and that pointer-type nodes are available before any trace or codegen macro references them.
