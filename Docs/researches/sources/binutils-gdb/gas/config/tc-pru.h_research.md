# Research: sources/binutils-gdb/gas/config/tc-pru.h

Source group: `group-000195-185379d6dc82`
Grouped report: `Docs/researches/groups/group-000195-185379d6dc82_research.md`

## `sources/binutils-gdb/gas/config/tc-pru.h`
- Purpose: target header wiring PRU-specific behavior into generic GAS through macros, hooks, and declarations.
- Key configuration: little-endian target (`TARGET_BYTES_BIG_ENDIAN 0`), PRU ELF target format via `TARGET_FORMAT`, `TARGET_ARCH bfd_arch_pru`, and `WORKING_DOT_WORD 1`.
- GAS hook surface: redirects core hooks to PRU implementations such as `md_begin`, `md_assemble`, `md_end`, `tc_frob_label`, `tc_fix_adjustable`, `TC_PARSE_CONS_EXPRESSION`, `TC_CONS_FIX_NEW`, `tc_regname_to_dw2regnum`, and `tc_cfi_frame_initial_instructions`.
- Relaxation/relocation policy: `TC_FORCE_RELOCATION`, `TC_FORCE_RELOCATION_SUB_SAME`, `TC_VALIDATE_FIX`, and `TC_VALIDATE_FIX_SUB` preserve PRU instruction/data relocations needed for linker relaxation; `MD_APPLY_SYM_VALUE(FIX) 0` means `md_apply_fix` receives raw values without auto-added symbol values.
- Debug/unwind settings: enables CFI pseudo-ops, sets `DWARF2_DEFAULT_RETURN_COLUMN 132`, `DWARF2_CIE_DATA_ALIGNMENT -1`, and explicitly disables `CFI_DIFF_EXPR_OK`, reflecting conservative treatment of text-section deltas.
- Integration role: this header is the ABI contract between the generic assembler and `tc-pru.c`; most backend behavior is selected here by macro rather than virtual dispatch.
- Risks/study notes: `TC_VALIDATE_FIX` hard-codes the relocation whitelist, so adding a new PRU reloc in `tc-pru.c` without updating this header can silently break relax/link behavior; the comments note unresolved assumptions around `.text` DIFF expressions and GDB portability, so relocation semantics deserve careful regression coverage.
