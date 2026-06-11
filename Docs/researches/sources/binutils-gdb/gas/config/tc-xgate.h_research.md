# Research: sources/binutils-gdb/gas/config/tc-xgate.h

Source group: `group-000205-9ba9d775ff0c`
Grouped report: `Docs/researches/groups/group-000205-9ba9d775ff0c_research.md`

## `sources/binutils-gdb/gas/config/tc-xgate.h`

- Purpose: GAS target header for XGATE, exposing architecture/format hooks and policy macros to the generic assembler.
- Important symbols/config:
  - `TC_XGATE`, `TC_M68K` (for MRI mode reuse), `TARGET_BYTES_BIG_ENDIAN 1`, `NO_PSEUDO_DOT 1`.
  - Target identity comes from functions: `TARGET_ARCH (xgate_arch())`, `TARGET_MACH (xgate_mach())`, `TARGET_FORMAT (xgate_arch_format())`.
  - Listing formatting is customized via `LISTING_*` macros and `xgate_listing_header()`.
  - Uses generic relax table via `TC_GENERIC_RELAX_TABLE md_relax_table`.
  - `TC_HANDLES_FX_DONE`, `DIFF_EXPR_OK`, and `MD_APPLY_SYM_VALUE 0` signal custom fixup handling.
  - Hooks: `TC_FORCE_RELOCATION -> tc_xgate_force_relocation`, `tc_fix_adjustable -> tc_xgate_fix_adjustable`, `elf_tc_final_processing -> xgate_elf_final_processing`, `tc_frob_symbol -> xgate_frob_symbol`.
- Dependencies/integration role:
  - Connects GAS core control flow to the C backend in `tc-xgate.c`.
  - Depends on backend functions to determine target format dynamically instead of using fixed constants.
- Risks:
  - Header comments mention relaxation support that is still disabled/unfinished; configuration and implementation are not fully aligned.
  - `LISTING_WORD_SIZE 1` with comments saying “word” can be confusing on a 16-bit instruction set.
- Study notes: compared with simpler headers, this one delegates more to runtime functions because XGATE target/ABI details are selected from options rather than hard-coded.
