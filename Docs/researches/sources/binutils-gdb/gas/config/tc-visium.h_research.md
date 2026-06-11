# Research: sources/binutils-gdb/gas/config/tc-visium.h

Source group: `group-000205-9ba9d775ff0c`
Grouped report: `Docs/researches/groups/group-000205-9ba9d775ff0c_research.md`

## `sources/binutils-gdb/gas/config/tc-visium.h`

- Purpose: GAS target configuration header for VISIUM. It binds the generic assembler core to `tc-visium.c` hooks and declares target-wide ABI/format assumptions.
- Important symbols/config:
  - `TC_VISIUM`, `TARGET_ARCH bfd_arch_visium`, `TARGET_FORMAT "elf32-visium"`, `TARGET_BYTES_BIG_ENDIAN 1`.
  - Enables local numeric labels (`LOCAL_LABELS_FB`), PC-relative diff expressions (`DIFF_EXPR_OK`), normal `.word` handling (`WORKING_DOT_WORD`), and CFI support (`TARGET_USE_CFIPOP 1`).
  - DWARF defaults are target-specific: min insn length `4`, return column `21`, CIE data alignment `-4`.
- Hooks into GAS:
  - Fixup control via `tc_fix_adjustable(FIXP) -> visium_fix_adjustable`.
  - Alignment and relaxation via `visium_handle_align`, `visium_relax_frag`.
  - PC-relative base via `MD_PCREL_FROM_SECTION -> visium_pcrel_from_section`.
  - Frame/debug helpers via `visium_cfi_frame_initial_instructions` and `visium_regname_to_dw2regnum`.
- Dependencies/integration role: depends on GAS core structs like `fix`, `frag`, `asection`, `segT`, plus BFD arch/format constants. This file is purely declarative glue; real semantics live in `tc-visium.c`.
- Risks:
  - Hard-coded endianness, ELF format, and DWARF register/stack conventions must match backend and toolchain ABI exactly.
  - `MAX_MEM_FOR_RS_ALIGN_CODE` is fixed-size and assumes specific worst-case alignment sequence sizing.
- Study notes: read this as the contract surface for the VISIUM backend; every macro here tells GAS which machine-dependent callbacks exist and which generic behaviors are overridden.
