# Research: sources/binutils-gdb/gas/config/tc-metag.h

Source group: `group-000188-d78ae39e4a77`
Grouped report: `Docs/researches/groups/group-000188-d78ae39e4a77_research.md`

## `sources/binutils-gdb/gas/config/tc-metag.h`

- Purpose: target configuration header connecting generic GAS hooks to the Meta backend.
- Important configuration:
  - Declares `TC_METAG`, `TARGET_ARCH bfd_arch_metag`, fixed `TARGET_FORMAT "elf32-metag"`, little-endian output, local numeric labels, and `DIFF_EXPR_OK`.
  - Declares `O_PIC_reloc` as `O_md1`, which is the key expression opcode used by `metag_parse_name` and the immediate parsers for GOT/PLT/TLS handling.
- Integration hooks:
  - Redirects fixup/reloc policy through `metag_fix_adjustable`, `metag_force_relocation`, and `MD_PCREL_FROM_SECTION`.
  - Enables `TC_HANDLES_FX_DONE`, meaning the backend explicitly controls `fx_done` in `md_apply_fix`.
  - Custom code alignment is wired with `HANDLE_ALIGN` and `MAX_MEM_FOR_RS_ALIGN_CODE`.
  - Installs custom symbol-suffix parsing through `md_parse_name` and marks the assembler as case-sensitive while extending legal symbol chars with `metag_symbol_chars`.
- Risks:
  - `TC_CASE_SENSITIVE` plus custom symbol-character support means parser behavior is intentionally stricter/different from many GAS targets; name handling bugs would surface in the frontend, not linker stages.
  - The custom `O_PIC_reloc` contract is shared implicitly with `tc-metag.c`; mismatches here would break reloc parsing in subtle ways.
- Study notes:
  - This file is compact but important: it explains which parts of GAS are delegated to target-specific Meta logic and highlights that Meta’s reloc/symbol parsing is more customized than its fixed-endian object format suggests.
