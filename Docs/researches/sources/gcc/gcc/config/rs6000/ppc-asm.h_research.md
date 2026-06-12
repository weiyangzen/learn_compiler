# Research: sources/gcc/gcc/config/rs6000/ppc-asm.h

## Purpose
This header provides assembler-side register aliases and function-entry/exit macros for PowerPC assembly written in GNU syntax. It normalizes symbol naming and descriptor conventions across ELFv2, older ppc64 ELF with `.opd`, AIX descriptor mode, and plain 32-bit ELF/PIC cases.

## Important APIs/data structures
- Register aliases: `r0`-`r31`, `cr0`-`cr7`, `f0`-`f31`, plus `v*` and `vs*` when `__ALTIVEC__` or `__VSX__` are enabled.
- Token glue helpers `XGLUE` and `GLUE`.
- Symbol/function macros:
  - `FUNC_NAME(name)`,
  - `JUMP_TARGET(name)`,
  - `FUNC_START(name)`,
  - `HIDDEN_FUNC(name)`,
  - `FUNC_END(name)`.
- Under `IN_GCC`, optional CFI helpers (`CFI_STARTPROC`, `CFI_ENDPROC`, etc.) depend on `HAVE_GAS_CFI_DIRECTIVE`.

## Control flow
The main control flow is preprocessor-driven ABI selection:
- `__powerpc64__ && _CALL_ELF == 2`: ELFv2 direct-entry functions, with a `__PCREL__` sub-branch for `@notoc`/localentry handling.
- `__powerpc64__` without ELFv2: creates `.opd` function descriptors and dot-prefixed entry points.
- `_CALL_AIXDESC`: emits AIX-style descriptors in `.got1`/`.got2`.
- Fallback: standard ELF symbol entry, with PIC-aware `JUMP_TARGET(name@plt)`.
This lets handwritten assembly source stay uniform while the macro layer emits the required ABI scaffolding.

## Dependencies
- Depends on assembler support for ELF/AIX descriptor constructs, `.localentry`, `.opd`, TOC references, and optionally `.cfi_*` directives.
- Uses predefined toolchain macros such as `__USER_LABEL_PREFIX__`, `_CALL_ELF`, `_CALL_AIXDESC`, `__PIC__`, and `__PCREL__`.

## Integration points
- Included by low-level runtime assembly in GCC/libgcc/libstdc++ for PowerPC.
- Couples directly to linker/ABI expectations around TOC setup, PLT calls, and hidden symbol emission.
- Register aliases improve readability but also shape portability of assembly snippets across assemblers.

## Risks
- This file encodes ABI calling-entry policy; a wrong branch or symbol form would create uncallable functions.
- The special handling of `toc` is subtle but necessary because the earlier alias would corrupt `.toc` syntax.
- Assembly authors may assume one calling convention while the macros emit another if compile-time flags differ.

## Test/build signals
- Best signals are assembly/link tests across ELFv2, legacy ppc64 ELF, AIX-desc, and 32-bit PIC/non-PIC configurations.
- CFI emission should be validated when `IN_GCC` and `HAVE_GAS_CFI_DIRECTIVE` are set.
- Symbol table inspection is especially useful here because the outputs are mostly naming/descriptor artifacts.
