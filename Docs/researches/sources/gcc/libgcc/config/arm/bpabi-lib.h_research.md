# Research: sources/gcc/libgcc/config/arm/bpabi-lib.h

## Purpose
Defines ARM BPABI/EABI aliasing macros that expose selected libgcc helpers under `__aeabi_*` names. It is a configuration header used during helper compilation, not a runtime implementation itself.

## Important APIs/Data Structures
Defines `RENAME_LIBRARY`, a series of `DECLARE_LIBRARY_RENAMES` macro expansions gated by `L_*` build symbols, `LIBGCC2_FIXEDBIT_GNU_PREFIX`, and `TARGET_HAS_NO_HW_DIVIDE`. The important interface is the creation of alias symbols like `__aeabi_lmul`, `__aeabi_d2lz`, and `__aeabi_f2uiz`.

## Control Flow
There is no runtime control flow; preprocessing selects exactly one `DECLARE_LIBRARY_RENAMES` definition based on which helper body is currently being built. Some cases also declare alternate `pcs("aapcs")` prototypes so aliased helpers use the correct ARM procedure-call standard.

## Dependencies
Depends on libgcc build macros like `L_muldi3`, `L_fixdfdi`, and architecture capability macros such as `__ARM_ARCH_EXT_IDIV__`. It is consumed by libgcc build units that want BPABI-compliant symbol exposure.

## Integration Points
This header connects generic libgcc helper names to the BPABI namespace expected by ARM EABI code. It affects linkage for division, conversion, and 64-bit arithmetic helpers across multiple ARM runtime objects.

## Risks
Because `DECLARE_LIBRARY_RENAMES` is repeatedly redefined under different guards, inclusion order and build context are critical. Missing or incorrect alias declarations would surface as link failures or ABI mismatches rather than local compile errors.

## Test/Build Signals
The main signal is successful linkage of ARM EABI code expecting `__aeabi_*` helper names. Symbol-table inspection and ABI-focused tests for converted helpers are the most direct validation tools.
