# Research: sources/binutils-gdb/gas/config/tc-tilepro.h

Source group: `group-000203-ef17a0915e82`
Grouped report: `Docs/researches/groups/group-000203-ef17a0915e82_research.md`

## `sources/binutils-gdb/gas/config/tc-tilepro.h`

Purpose: TILEPro GAS backend header defining target constants, hook macros, fix payload type, alignment handling, and DWARF defaults.

- Important symbols/config:
  - Fixed target identity: `TARGET_ARCH bfd_arch_tilepro`, `TARGET_FORMAT "elf32-tilepro"`, `TARGET_BYTES_BIG_ENDIAN 0`.
  - Uses `md_number_to_chars number_to_chars_littleendian`, reflecting fixed little-endian output in this header.
  - Fix payload type: `TC_FIX_TYPE const struct tilepro_operand *`.
  - Hook bindings: `HANDLE_ALIGN`, `TC_CONS_FIX_NEW`, `md_parse_name`, `tc_fix_adjustable`, `tc_unrecognized_line`, CFI registration helpers.
  - DWARF settings: return column 55, `DWARF2_CIE_DATA_ALIGNMENT (-4)`, instruction length 8.

- Dependencies:
  - Includes `opcode/tilepro.h` and depends on GAS hook macros/types.

- Integration role:
  - Like TILE-Gx, declares no machine-dependent relax/convert pass support here; unexpected calls are fatal.
  - Delegates alignment filler generation to `tilepro_handle_align`.
  - Connects CFI initialization and register-name translation to TILEPro backend functions.

- Risks:
  - Hardcoded little-endian and ELF32 assumptions here must match the rest of the backend; there is no runtime target-format switch like TILE-Gx.
  - Identity `md_section_align` means final section-size alignment is entirely external or explicit.

- Study notes:
  - This header is the concise compatibility layer showing TILEPro is implemented as a fixed-size bundled target with custom fix-data and explicit alignment fill logic.
