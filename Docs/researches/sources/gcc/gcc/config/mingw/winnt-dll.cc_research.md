# Research: sources/gcc/gcc/config/mingw/winnt-dll.cc

## Purpose
This file implements PE/COFF symbol legalization for MinGW, turning eligible symbols into dllimport references or refptr/far-address indirections as needed by Windows linking rules.

## Important APIs/Data Structures
- `dllimport_hasher` and the GC-managed `dllimport_map` cache unique synthetic declarations keyed by original `tree` declarations.
- `is_imported_p(rtx)` checks whether an RTL symbol is already marked as dllimport or stub-variable backed.
- `mingw_GOT_alias_set()` creates a dedicated alias set for these synthetic GOT-like references.
- `get_dllimport_decl(tree decl, bool beimport)` builds or reuses the synthetic `VAR_DECL` and associated `SYMBOL_REF`.
- `legitimize_pe_coff_extern_decl()`, `legitimize_dllimport_symbol()`, and `legitimize_pe_coff_symbol()` perform the address rewriting.

## Control Flow
The main entry point is `legitimize_pe_coff_symbol()`. It first exits for non-PE/COFF targets, then checks dllimport-marked symbols, then falls back to external-symbol refptr legalization when `PE_COFF_LEGITIMIZE_EXTERN_DECL` allows it. Synthetic declarations are memoized in `dllimport_map`, given target-specific names such as `__imp_...` or `refptr...`, wrapped in `MEM`, and optionally forced into registers.

## Dependencies
- Depends on GCC RTL/tree/back-end infrastructure such as `build_decl`, `gen_rtx_SYMBOL_REF`, `gen_const_mem`, alias sets, and `targetm.strip_name_encoding`.
- Includes `winnt.h` for target declarations and `gt-winnt-dll.h` for GC metadata support.
- Optional `SUB_TARGET_RECORD_STUB` support lets subtargets record created stub symbols.

## Integration Points
- Called from backend address-legitimization paths when PE/COFF symbol references need rewriting.
- Cooperates with symbol flags like `SYMBOL_REF_DLLIMPORT_P`, `SYMBOL_REF_STUBVAR_P`, and `SYMBOL_REF_EXTERNAL_P`.
- Shares aliasing expectations with the rest of the MinGW backend through `mingw_GOT_alias_set()`.

## Risks
- This code synthesizes declarations and RTL by hand; naming, flagging, or alias-set mistakes would corrupt code generation.
- The logic distinguishes between true dllimport symbols and refptr externals, so incorrect target predicates can lead to wrong indirection forms.
- Cache correctness depends on the original declaration identity remaining stable.

## Test/Build Signals
Signals include successful MinGW PE/COFF code generation for dllimport functions/data, correct lowering of external symbol addresses, and no duplicate synthetic-symbol creation across compilations.
