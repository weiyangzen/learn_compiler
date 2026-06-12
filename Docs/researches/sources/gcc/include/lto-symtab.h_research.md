# Research: sources/gcc/include/lto-symtab.h

## Purpose
This header defines the enum vocabulary used to describe symbols in GCC's LTO and plugin symbol-table interfaces. It does not implement symbol-table logic; it standardizes the classification values other components exchange.

## Important APIs/data structures
- `enum gcc_plugin_symbol_kind`: symbol definition state categories such as `GCCPK_DEF`, `GCCPK_WEAKDEF`, `GCCPK_UNDEF`, `GCCPK_WEAKUNDEF`, and `GCCPK_COMMON`.
- `enum gcc_plugin_symbol_visibility`: ELF-style visibility categories `GCCPV_DEFAULT`, `GCCPV_PROTECTED`, `GCCPV_INTERNAL`, and `GCCPV_HIDDEN`.
- `enum gcc_plugin_symbol_type`: high-level symbol kinds `GCCST_UNKNOWN`, `GCCST_FUNCTION`, and `GCCST_VARIABLE`.
- `enum gcc_plugin_symbol_section_kind`: coarse section placement values `GCCSSK_DEFAULT` and `GCCSSK_BSS`.
- There are no structs or function declarations; the file is purely a shared type contract.

## Control flow
There is no runtime control flow inside the header. Its effective flow is external: producers of symbol metadata choose one enum value from each category, and consumers branch on those values when deciding visibility handling, resolution rules, or section treatment during LTO and plugin processing.

## Dependencies
- No includes and no external macros beyond the include guard.
- Conceptually depends on GCC plugin and LTO components that interpret these enums consistently.
- The comments identify the file as "Data types used in the IL symbol table," which anchors its domain even though the definitions are intentionally minimal.

## Integration points
This header is an ABI and API seam between GCC proper, link-time optimization code, and plugins that need to exchange symbol metadata. Because the values are shared enums rather than opaque structs, integration is lightweight and suitable for C-compatible plugin interfaces.

## Risks
- The contract is very small, so any semantic change to enum ordering or meaning would ripple across plugin and LTO consumers.
- `GCCST_UNKNOWN` and `GCCSSK_DEFAULT` leave room for ambiguous handling if downstream code assumes more precise classification.
- With no helper functions or documentation beyond enum names, correctness depends on consumers applying the intended semantics consistently.

## Test/build signals
The best build signal is stable compilation of any plugin or LTO component that includes this header and switches on these enums. Because there is no code here, regressions are most likely to appear as ABI mismatches, missing enum cases, or warning-triggering switches in downstream code rather than as failures in this header alone.
