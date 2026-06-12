# Research: sources/gcc/libdecnumber/decDPDSymbols.h

## Purpose
`decDPDSymbols.h` provides build-time symbol rewriting for the DPD conversion tables. It allows the same generated table names to participate in libgcc builds under internal `__dec...` symbol names.

## Important APIs/Data Structures
This header exposes no functions or structs. Its important content is the macro mapping of table identifiers: `BCD2DPD`, `BIN2BCD8`, `BIN2CHAR`, `BIN2DPD`, `DPD2BCD8`, `DPD2BIN`, `DPD2BINK`, and `DPD2BINM`. These correspond directly to the optional arrays emitted by `decDPD.h`.

## Control Flow
The control flow is purely preprocessor-based:

- The include guard prevents duplicate macro redefinitions.
- The alias block only activates under `IN_LIBGCC2`.
- If active, table references are rewritten before the compiler sees the corresponding declarations or uses.

There is no runtime path or data initialization logic in this file.

## Dependencies
The file is self-contained. It depends on inclusion before `decDPD.h`’s table declarations or before any use sites that refer to those table symbols. `decDPD.h` satisfies that requirement by including this header at the top.

## Integration Points
This header connects the generated DPD table bundle with GCC runtime symbol policies. It is especially important because the tables in `decDPD.h` are globals; without renaming, they could collide with other linkage domains or violate libgcc symbol naming conventions.

## Risks
The main risk is inconsistency: if some units see renamed table symbols and others do not, linking will fail or bind to the wrong globals. Because the mappings are macro-based rather than linker-script based, inclusion order and compile definitions matter directly.

## Test/Build Signals
There is no executable behavior to test here. The `IN_LIBGCC2` conditional is the main build signal, and link success in libgcc mode is the practical validation that the remapping is being applied correctly.
