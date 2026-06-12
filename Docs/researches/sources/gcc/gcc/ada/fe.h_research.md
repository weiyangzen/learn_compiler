# Research: sources/gcc/gcc/ada/fe.h

## Purpose
Acts as the central manually maintained C declaration bridge from GNAT Ada front-end packages into `gigi` and related GCC-interface code. It exposes Ada globals, enums, helper functions, AST accessors, semantic queries, and mutation hooks needed during translation from GNAT trees to GCC trees.

## Important APIs/Data Structures
- Imports front-end state such as `Serious_Errors_Detected`, debug flags, option flags, target properties, and error-message temporaries.
- Exposes semantic mutators like `Set_Alignment`, `Set_Esize`, `Set_RM_Size`, `Set_Has_No_Elaboration_Code`.
- Exposes AST/entity queries across many packages: `Is_Base_Type`, `Compile_Time_Known_Value`, `Defining_Entity`, `First_Actual`, `Storage_Model_*`, `Get_RT_Exception_Entity`, `Get_External_Name`, and many more.
- Defines small C-side helpers: `No_Uint_To_0`, `struct c_array`, type aliases `B/E/N`, and inline `Convention`.

## Control Flow
- Mostly declarative: `#define` name remappings align C identifiers with Ada linker names.
- A few inline helpers normalize conventions or preserve old semantics (`No_Uint_To_0`, `Convention`).
- Runtime behavior comes from the imported Ada implementations, not this header itself.

## Dependencies
- Depends on GNAT fundamental types (`Node_Id`, `Entity_Id`, `Uint`, `Boolean`, `Mechanism_Type`, etc.) from surrounding headers.
- Consumers are GCC-interface translation units such as `gigi`, `decl`, `trans`, and `cuintp`.

## Integration Points
- Core glue layer between Ada semantic analysis packages and GCC back-end translation code.
- Comments require matching Ada declarations to be explicitly marked, reinforcing bidirectional maintenance.
- Closely coupled with `types.h`, `sinfo.h`, `einfo` utilities, and other GNAT-generated headers.

## Risks
- Manual synchronization burden is high; stale declarations can silently miscompile.
- The header spans many subsystems, so type drift or renamed Ada symbols has wide blast radius.
- Many imports expose mutable compiler internals, making misuse by GCC-side code easy.

## Test/Build Signals
- Inclusion and linkage across GCC-interface objects are the main build signals.
- Effective validation is compiler bootstrap/regression coverage that exercises translation, semantics, restrictions, exception lowering, and debug info generation.
