# Research: sources/gcc/gcc/config/avr/builtins.def

## Purpose
`builtins.def` is the declarative inventory of AVR built-in functions. It assigns user-visible builtin names, argument counts, type descriptors, lowering strategy, optional fallback library names, and attributes. The file is data-driven and is meant to be included under a caller-defined `DEF_BUILTIN(...)` macro.

## Important APIs/Data Structures
- `DEF_BUILTIN(NAME, N_ARGS, TYPE, ICODE, LIBNAME, ATTRS)`: the core declaration interface used by the including code.
- `AVR_FIRST_C_ONLY_BUILTIN_ID`: marks the first builtin that is C-only, because later entries rely on named address spaces or fixed-point types.
- Builtin categories present in the file:
  - Direct instruction mappings: `NOP`, `SEI`, `CLI`, `WDR`, `SLEEP`.
  - ISA-or-fallback operations: `SWAP`, `FMUL`, `FMULS`, `FMULSU`.
  - Complex custom lowering: `DELAY_CYCLES`, `NOPS`, `MASK1`, `INSERT_BITS`.
  - Address-space-sensitive string helpers: `STRLEN_FLASH`, `STRLEN_FLASHX`, `STRLEN_MEMX`.
  - Fixed-point Embedded C builtins for abs, round, leading-sign count, and bit reinterpretation, including GCC extensions.

## Control Flow
- The including source defines `DEF_BUILTIN` and processes each row to create builtin IDs, declarations, dispatch tables, or expansion metadata.
- Entries with real `ICODE` names can lower directly to insns or expanders.
- Entries with `ICODE` set to `nothing` and `N_ARGS == -1` require custom expansion logic in backend code, explicitly referenced by comments.
- Some entries carry `LIBNAME`, allowing fallback runtime calls when no direct instruction expansion is used.

## Dependencies
- Depends on type nodes such as `void_ftype_void`, `strlen_flash_node`, and multiple fixed-point type descriptors being prepared by the includer.
- Depends on AVR backend expansion logic mentioned in comments, especially `avr_expand_builtin()` and the C-only filter in `avr_builtin_C_only_p()`.
- Closely tied to [`stdfix.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/avr/stdfix.h), which exposes many of the fixed-point builtins as standard-like macros.

## Integration Points
- Feeds builtin registration and expansion logic in the AVR backend.
- Supplies library fallback names for libgcc or AVR-LibC interoperability, especially the string and fixed-point helpers.
- Connects language restrictions to C versus C++ frontend behavior through the C-only boundary marker.

## Risks
- The file mixes instruction-backed, runtime-backed, and custom-expanded builtins; mismatched metadata can produce wrong-folding behavior or invalid fallback calls.
- The comments make clear that some builtins are unsupported in C++ because of address spaces or fixed-point types; losing that distinction would introduce frontend/backend mismatches.
- Fixed-point builtins depend on exact type-node wiring and naming consistency with `stdfix.h`.

## Test/Build Signals
- Build signal: inclusion requires a properly defined `DEF_BUILTIN` macro and all referenced type/attribute nodes.
- Good regression coverage includes builtin declaration tests, expansion tests for instruction-backed entries, and fallback-link tests for `LIBNAME`-based entries.
- `stdfix.h` macro usability is a secondary validation signal for the fixed-point portion of this file.
