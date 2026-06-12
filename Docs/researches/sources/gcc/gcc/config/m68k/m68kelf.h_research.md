# Research: sources/gcc/gcc/config/m68k/m68kelf.h

## Purpose
`m68kelf.h` is an ELF/SVR4-oriented overlay for the base m68k target configuration. It adjusts assembler syntax, switch-table emission, return/static-chain register choices, startup files, BSS/common output, and debugger numbering to match the expected m68k ELF environment.

## Important APIs/Data Structures
- Syntax overrides: `REGISTER_PREFIX "%"`, `LOCAL_LABEL_PREFIX "."`, `USER_LABEL_PREFIX ""`, and `ASM_COMMENT_START "|"`.
- Switch/jump-table hooks: `SWBEG_ASM_OP`, `ASM_RETURN_CASE_JUMP`, `JUMP_TABLES_IN_TEXT_SECTION`, and `ASM_OUTPUT_BEFORE_CASE_LABEL`.
- ABI register overrides: `M68K_STRUCT_VALUE_REGNUM A0_REG`, `STATIC_CHAIN_REGNUM A1_REG`, and `M68K_STATIC_CHAIN_REG_NAME`.
- Assembly emission hooks: `ASM_OUTPUT_ALIGN`, `ASM_OUTPUT_COMMON`, `ASM_OUTPUT_LOCAL`, `ASM_OUTPUT_ALIGNED_BSS`, and `BSS_SECTION_ASM_OP`.
- Link/startfile specs: `STARTFILE_SPEC "crtbegin.o%s"` and `ENDFILE_SPEC "crtend.o%s"`.
- Debug mapping: `DEBUGGER_REGNO(REGNO) (REGNO)`.

## Control Flow
- The header assumes `m68k.h` has already supplied defaults, then uses `#undef/#define` to replace selected policies.
- During switch lowering, `ASM_OUTPUT_BEFORE_CASE_LABEL` emits a `.swbeg` record before case tables, and `ASM_RETURN_CASE_JUMP` chooses the jump form depending on ColdFire and long-offset settings.
- During code generation for structure returns and nested functions, the target now routes structure-return pointers through `a0` and the static chain through `a1`.
- Object emission uses `.comm`, `.lcomm`, and `.section .bss` spellings appropriate for the ELF environment and avoids user-symbol underscore decoration.

## Dependencies
- Depends on core register names and predicates from `m68k.h`, such as `A0_REG`, `A1_REG`, `ADDRESS_REG_P`, `TARGET_COLDFIRE`, and `TARGET_LONG_JUMP_TABLE_OFFSETS`.
- Relies on GCC assembly helpers like `assemble_name`, `asm_output_aligned_bss`, and `XVECLEN(PATTERN(TABLE), 1)`.
- Is intended to be included by an m68k ELF subtarget configuration rather than compiled standalone.

## Integration Points
- Alters the ABI surface seen by `m68k.cc` helpers that consult `M68K_STRUCT_VALUE_REGNUM`, `STATIC_CHAIN_REGNUM`, and debug numbering macros.
- Integrates with `config/m68k.md` patterns by redefining `ASM_RETURN_CASE_JUMP` and table-label output behavior.
- Startup file specs tie the target into the GCC driver/linker pipeline for ELF runtimes that use `crtbegin`/`crtend`.
- Assembler syntax changes align the target with ELF toolchains that expect `%` registers and no leading underscore on symbols.

## Risks
- Structure-return and static-chain register changes are ABI-critical; any caller/callee mismatch would corrupt returns or nested-function calls.
- This header duplicates logic also visible in other subtargets, especially the case-jump template, so maintenance drift is possible.
- The direct `DEBUGGER_REGNO` identity mapping differs from the Sun-style mapping used in the base header; debug consumers must match the selected ABI.
- Startup object assumptions (`crtbegin`/`crtend`) are toolchain-specific and can break nonstandard link environments if reused blindly.

## Test/Build Signals
- The file is mostly a macro overlay, so build success depends on it being included after `m68k.h` exactly as comments indicate.
- Comments explicitly describe its derivation from `m68kv4.h`, signaling it is preserving established ABI behavior rather than inventing a new one.
- Switch-table support and common/BSS output are visible compiler-driver and assembler integration points, so regressions should appear in generated assembly and link behavior.
- No direct tests are embedded here; confidence comes from target builds that exercise ELF startup files, jump tables, and struct-return calls.
