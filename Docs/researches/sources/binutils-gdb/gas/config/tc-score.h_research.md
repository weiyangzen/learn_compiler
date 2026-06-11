# Research: sources/binutils-gdb/gas/config/tc-score.h

Source group: `group-000198-2eafa52a9a6f`
Grouped report: `Docs/researches/groups/group-000198-2eafa52a9a6f_research.md`

## `sources/binutils-gdb/gas/config/tc-score.h`
Purpose: target glue header that registers Score-specific behavior with GAS through preprocessor hooks and target constants.

Important symbols/configuration:
- Target identity:
  - `TARGET_ARCH bfd_arch_score`
  - `TARGET_FORMAT (target_big_endian ? "elf32-bigscore" : "elf32-littlescore")`
- GAS capability flags:
  - `WORKING_DOT_WORD`, `DIFF_EXPR_OK`, `RELOC_EXPANSION_POSSIBLE`
  - `MAX_RELOC_EXPANSION 2`
  - `MAX_MEM_FOR_RS_ALIGN_CODE(p2align, max) (3 + 4)` for alignment relaxation budgeting.
- Hook bindings:
  - `md_relax_frag` -> `score_relax_frag`
  - `TC_VALIDATE_FIX` -> `score_validate_fix`
  - `TC_FORCE_RELOCATION` -> `score_force_relocation`
  - `tc_fix_adjustable` -> `score_fix_adjustable`
  - `elf_tc_final_processing` -> `score_elf_final_processing`
- Fragment-private data:
  - `struct score_tc_frag_data { unsigned int is_insn; struct fix *fixp; }`
  - `TC_FRAG_TYPE` and `TC_FRAG_INIT` attach instruction-ness and first fix pointer to frags.
- GOT symbol naming differs by object format:
  - `GLOBAL_OFFSET_TABLE_NAME` is `_GLOBAL_OFFSET_TABLE_` for ELF, `__GLOBAL_OFFSET_TABLE_` otherwise.

Dependencies/integration role:
- Bridges GAS core to the Score backend implemented in `tc-score.c`/`tc-score7.c`.
- Assumes GAS/BFD types like `asection`, `fragS`, `fix`, and ELF integration macros are available from surrounding assembler headers.

Risks:
- Hook macros define core assembler behavior; wrong bindings would break relaxation, fixup validation, or ELF finalization globally for the target.
- `TC_FRAG_INIT` infers instruction frags from `fr_type == rs_machine_dependent`; backend logic depends on that convention remaining true.

Study notes:
- Read this file first to understand which GAS extension points the backend overrides.
- `TC_FRAG_TYPE` is important context for `tc-score.c` frag conversion logic, especially `is_insn` and chained `fixp` handling.
