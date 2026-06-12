# Research: sources/gcc/gcc/config/arm/symbian.h

## Purpose
This header configures ARM code generation for Symbian OS. It disables default builtin expansion, forces hidden visibility, sets ABI-relevant type defaults, chooses assembler defaults, and adapts linking and vague-linkage behavior to Symbian’s DLL model.

## Important APIs/data structures
- Front-end spec macros: `CC1_SPEC`, `CC1PLUS_SPEC`.
- Link/runtime macros: `STARTFILE_SPEC`, `ENDFILE_SPEC`, `LIB_SPEC`, `TARGET_DLLIMPORT_DECL_ATTRIBUTES`.
- Assembler and builtin hooks: `SUBTARGET_ASM_FLOAT_SPEC`, `TARGET_OS_CPP_BUILTINS`.
- Section/ABI policies: `ARM_EABI_CTORS_SECTION_OP`, `ARM_EABI_DTORS_SECTION_OP`, `TARGET_ARM_DYNAMIC_VAGUE_LINKAGE_P`, `TARGET_DEFAULT_WORD_RELOCATIONS`, `ARM_TARGET2_DWARF_FORMAT`.

## Control flow
- `CC1_SPEC` forces `-fno-builtin`, hidden visibility, non-short enums, and short `wchar_t` unless the user explicitly overrides them.
- Preprocessor builtins include BPABI defaults plus Symbian-specific `__GXX_MERGED_TYPEINFO_NAMES=0` and `__symbian__`.
- Constructor/destructor array section flags are rewritten from writable to alloc-only.

## Dependencies
- Depends on BPABI support and generic ARM EABI section naming.
- Assumes the Symbian runtime and linker expect explicit export markings and do not use generic `crt*.o` or default libraries.

## Integration points
- Front-end option injection for all Symbian compilations.
- C++ RTTI/typeinfo behavior and dynamic linkage policy.
- Assembler defaults for VFP and `armv5t`.

## Risks
- This header encodes several platform assumptions that intentionally differ from standard C/C++ library expectations, especially builtin semantics and symbol visibility.
- Hidden-by-default visibility and no-default-libraries can make porting failures abrupt.
- The vague-linkage and typeinfo settings are tightly coupled to Symbian DLL behavior.

## Test/build signals
- Driver/spec tests should verify the forced `cc1` options and empty start/end/library specs.
- Preprocessor and ABI tests should check `__symbian__`, `wchar_t`, enum width, and typeinfo macros.
- Link tests for exported/imported symbols are important because visibility policy is central here.
