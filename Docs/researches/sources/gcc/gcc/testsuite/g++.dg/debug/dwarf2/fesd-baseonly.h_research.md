# Research: sources/gcc/gcc/testsuite/g++.dg/debug/dwarf2/fesd-baseonly.h

## Purpose
This file is a GCC testsuite artifact for debug-info emission and DWARF shaping. It uses `fesd-baseonly.h` to lock in a narrow regression scenario rather than provide reusable production logic.

## Important APIs/data structures
- Named classes/structs/enums/unions: gstruct_base_ordy_decl_not, gstruct_base_ordy_defn_not, gstruct_base_ordy_decl_ref_base, gstruct_base_ordy_defn_ref_base, gstruct_base_ordy_defn_ptr_base, gstruct_base_ordy_defn_fld_base, and 8 more.
- Direct includes that shape semantics: "fesd.h".
- Template machinery is part of the surface area, so parsing and instantiation behavior are part of the contract.

## Control flow
The file is primarily declarative; diagnostics or codegen are triggered by declarations, initializers, templates, or attributes rather than long function bodies. Statement-level flow is minimal, which is typical for a focused regression testcase.

## Dependencies
Direct include dependencies: "fesd.h".

## Integration points
The file is designed to be included by one or more driver translation units, so line-sensitive behavior depends on those includers as well as the header itself.

## Risks
The main risk is regression drift in a narrowly scoped testcase: small parser, mangler, or codegen changes may alter behavior without changing the file's local structure much.

## Test/build signals
Build/test signal summary: 42 lines, 2242 bytes, header/include-style participation.
