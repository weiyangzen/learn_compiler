# Research: sources/binutils-gdb/gas/config/tc-alpha.h

Source group: `group-000175-0f4c55970192`
Grouped report: `Docs/researches/groups/group-000175-0f4c55970192_research.md`

## `sources/binutils-gdb/gas/config/tc-alpha.h`
Purpose: Alpha backend header that binds generic GAS hooks to the Alpha implementation in `tc-alpha.c`. It defines target identity, object-format selection, relocation policy hooks, fixup extensions, alignment hooks, and CFI defaults.

Important symbols/configuration:
- Target identity and format:
  - `TC_ALPHA`, `TARGET_ARCH bfd_arch_alpha`, `TARGET_BYTES_BIG_ENDIAN 0`.
  - `TARGET_FORMAT` dispatches among ECOFF, ELF, and EVAX via `OUTPUT_FLAVOR`; `ELF_TARGET_FORMAT` has a FreeBSD override.
- Generic GAS behavior toggles:
  - `NEED_LITERAL_POOL`, `REPEAT_CONS_EXPRESSIONS`, `WORKING_DOT_WORD`, `DIFF_EXPR_OK`, `RELOC_REQUIRES_SYMBOL`, `MD_APPLY_SYM_VALUE(FIX) 0`.
- Backend hooks:
  - `TC_FORCE_RELOCATION`, `tc_fix_adjustable`, `tc_frob_label`, `md_cons_align`, `HANDLE_ALIGN`.
  - ECOFF-only `tc_frob_file_before_adjust`; non-EVAX `tc_frob_file_before_fix`.
  - ELF-only `md_finish`, `md_elf_section_letter`, `md_elf_section_flags`.
- Extended fixup payload:
  - `TC_FIX_TYPE struct alpha_fix_tag` with `next_reloc` and `info` fields supports literal/lituse/gpdisp sequence tracking.
  - `TC_INIT_FIX_DATA` and `TC_FIX_DATA_PRINT` wire initialization/debug printing.
- ABI/debug defaults:
  - `TARGET_USE_CFIPOP`, `tc_cfi_frame_initial_instructions`.
  - DWARF defaults: line insn length `4`, return column `26`, CIE data alignment `-8`.

Dependencies and integration role:
- Declares backend functions implemented in `tc-alpha.c`, including relocation forcing, ECOFF postprocessing, label/alignment hooks, and CFI initialization.
- Encodes whether explicit `!relocation_op!sequence_number` syntax is enabled: `RELOC_OP_P` is ELF-only.
- EVAX-specific macros alter symbol canonicalization, implicit `.lcomm` alignment, and `TC_CONS_FIX_NEW` relocation selection.

Risks and study notes:
- This header is where compile-time object-format branching becomes assembler policy; many behavioral differences are invisible unless both this file and `tc-alpha.c` are read together.
- `TC_VALIDATE_FIX_SUB` differs across EVAX and ECOFF and affects when subtraction fixups are considered valid.
- `tc_fix_adjustable` plus `RELOC_REQUIRES_SYMBOL` is important for understanding why many Alpha relocs survive into object output even when values appear resolvable.
- Best read alongside generic GAS hook sites and `tc-alpha.c`; on its own it gives policy shape, not operational detail.
