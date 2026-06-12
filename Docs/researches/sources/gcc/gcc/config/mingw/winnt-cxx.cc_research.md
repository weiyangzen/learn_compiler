# Research: sources/gcc/gcc/config/mingw/winnt-cxx.cc

## Purpose
This file provides C++-specific Windows DLL import/export behavior for class members, thunks, vtables, and typeinfo objects.

## Important APIs/Data Structures
- Policy predicates: `i386_pe_type_dllimport_p()` and `i386_pe_type_dllexport_p()`.
- Small helpers: `maybe_add_dllimport()` and `maybe_add_dllexport()`.
- Main class hook: `i386_pe_adjust_class_at_definition(tree t)`.
- The implementation inspects `TYPE_FIELDS`, `CLASSTYPE_VTABLES`, `CLASSTYPE_TYPEINFO_VAR`, declaration flags, and attributes such as `dllimport` and `dllexport`.

## Control Flow
At class-definition time, the backend hook checks type attributes. For `dllexport`, it propagates export markers to relevant static members, methods, thunks, vtables, and the base typeinfo declaration. For `dllimport`, it sets `DECL_DLLIMPORT_P` on eligible members and thunks without touching typeinfo objects.

## Dependencies
- Depends on C++ frontend tree structures from `cp/cp-tree.h`.
- Uses attribute helpers such as `lookup_attribute`, `decl_attributes`, `tree_cons`, and identifier creation.
- Relies on later attribute-merge logic in generic tree handling, as noted in comments.

## Integration Points
- Hooks into the Windows target's C++ class-adjustment path.
- Coordinates with generic attribute merging and with later code-generation logic that interprets `DECL_DLLIMPORT_P` and `dllexport` attributes.

## Risks
- The file deliberately diverges from MSVC for inline member functions and template instantiations; that semantic difference can surprise users.
- Import/export propagation is selective, especially for artificial methods and typeinfo, so subtle C++ ABI cases depend on these exclusions being correct.
- The comments note reliance on out-of-class definitions clearing dllimport state later, which makes behavior distributed across files.

## Test/Build Signals
Useful signals are C++ DLL import/export tests involving inline members, thunks, vtables, typeinfo, static data members, and template instantiations on Windows targets.
