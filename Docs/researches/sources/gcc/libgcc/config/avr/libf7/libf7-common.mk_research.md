# Research: sources/gcc/libgcc/config/avr/libf7/libf7-common.mk

## Purpose
This make fragment is the central inventory and policy file for LIBF7 module generation. It declares which C and assembly parts exist, how wrapper groups are partitioned, which modules need special compile flags such as call-prologue support or strict-X handling, and which symbol inventories feed the rename generators.

## Important APIs/Data Structures
- C module list: `F7_C_PARTS`, covering conversion, arithmetic, comparisons, constants, transcendental functions, and helpers.
- Assembly module list: `F7_ASM_PARTS`, covering primitive mantissa operations, conversions, classification, wrappers, and ABI adapters.
- Wrapper groups:
  - `g_ddd`, `g_xdd_cmp`, `g_dx`, `g_xd` for libgcc-style exports.
  - `m_ddd`, `m_ddx`, `m_dd`, `m_xd` for libm-style exports.
- Flag sets: `CALL_PROLOGUES`, `STRICT_X`.
- Rename inventories: `F7F`, `F7F_cst`, `F7F_asm`.

## Control Flow
There is no runtime behavior. The file accumulates variable lists that later make fragments iterate over. The ordering matters because generated headers and object rules consume these inventories to emit renames, wrappers, and module-specific object files. Separate lists distinguish algorithmic C code, primitive assembly code, wrapper-only assembly, and symbol-renaming inventories.

## Dependencies
- Consumed by the LIBF7 build rules and generator scripts `f7renames.sh` and `f7wraps.sh`.
- Implicitly depends on matching `#ifdef F7MOD_*` blocks in `libf7.c` and matching modules in `libf7-asm.sx`.
- Uses standard make list concatenation and conditional inclusion patterns.

## Integration Points
- Supplies the canonical module universe for `libf7-c-object.mk` and `libf7-asm-object.mk`.
- Supplies wrapper-function groupings to `f7wraps.sh`, which then emits `f7-wraps.h`.
- Supplies rename inventories to `f7renames.sh`, which emits `f7-renames.h`.
- `CALL_PROLOGUES` and `STRICT_X` are policy hooks that likely feed per-module compile flags elsewhere in the build.

## Risks
- This file is the single source of truth for many generators; a typo here can simultaneously break object generation, rename coverage, and wrapper exports.
- Comments show some constants are intentionally omitted or handled via aliases; misunderstanding that can create duplicate-symbol or dead-code issues.
- Divergence between module names here and `F7MOD_*` guards in source files is a high-probability maintenance hazard.

## Test/Build Signals
- The long curated lists are themselves the strongest signal that LIBF7 is built as a fine-grained modular runtime, not as one monolithic object.
- Separation between `g_*` and `m_*` wrapper groups exposes ABI/export intent directly in build metadata.
- Presence of `CALL_PROLOGUES` and `STRICT_X` shows some functions require special AVR codegen handling during the build.
