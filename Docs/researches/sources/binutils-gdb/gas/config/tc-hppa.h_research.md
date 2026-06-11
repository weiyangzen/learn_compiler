# Research: sources/binutils-gdb/gas/config/tc-hppa.h

Source group: `group-000182-f920a65f873f`
Grouped report: `Docs/researches/groups/group-000182-f920a65f873f_research.md`

## `sources/binutils-gdb/gas/config/tc-hppa.h`

Target integration header for the HPPA GAS backend. It exposes only the backend hooks/macros that generic GAS expects, while selecting object format, relocation policies, label handling, DWARF behavior, and a few PA-specific parser rules.

Important symbols and configuration:
- Declares the target as big-endian HPPA: `TARGET_BYTES_BIG_ENDIAN`, `TARGET_ARCH bfd_arch_hppa`, `WORKING_DOT_WORD`.
- Chooses BFD target format based on `OBJ_ELF`/`OBJ_SOM`, `TARGET_ARCH_SIZE`, and OS flavor (`TE_LINUX`, `TE_NetBSD`).
- Exposes core backend hooks from `tc-hppa.c`: `pa_define_label`, `parse_cons_expression_hppa`, `cons_fix_new_hppa`, `hppa_force_relocation`, `pa_check_eof`, `hppa_force_reg_syms_absolute`, plus ELF-only final-processing/CFI helpers.
- Wires HPPA behavior into GAS through macros:
  - `tc_frob_file -> pa_check_eof`
  - `tc_frob_label(sym) -> pa_define_label(sym)`
  - `TC_PARSE_CONS_EXPRESSION`, `TC_CONS_FIX_NEW`
  - `tc_fix_adjustable`, `TC_FORCE_RELOCATION`
  - `TC_VALIDATE_FIX_SUB` to allow PA PIC/register arithmetic cases
  - `md_optimize_expr -> hppa_force_reg_syms_absolute`
- `TC_EOL_IN_INSN` is notable: `!` is end-of-line except when used after a comma inside an instruction.

Dependencies and integration role:
- Pulls in BFD HPPA headers (`elf32-hppa.h`, `elf64-hppa.h`, or `som.h`) to align assembler-side relocation/symbol logic with object format backends.
- Defines symbol-pruning behavior via `tc_frob_symbol`: ELF path suppresses unused undefined/default-visibility and synthetic marker symbols; SOM path suppresses unused imports and local absolutes.
- Enables difference expressions (`DIFF_EXPR_OK`) for SOM and ELF with caveats captured in backend code.
- ELF-only block configures DWARF/CFI integration, including register mapping, default return column, FDE relocation sizes, and HP-UX-specific `.eh_frame` mutability.

Risks and sharp edges:
- The header contains substantial object-format policy, despite comments warning against it; behavior is split between this file and `tc-hppa.c`, so semantic changes often require touching both.
- Several macros encode non-obvious backend contracts, especially `tc_frob_symbol`, `TC_FORCE_RELOCATION`, `TC_VALIDATE_FIX_SUB`, and ELF `md_elf_symbol_type[_change]`; these can affect linker-visible output without any local call sites.
- ELF and SOM differ in what symbols are pruned and what difference expressions are legal, so build-mode changes can alter emitted objects in surprising ways.

Study notes:
- Read this header as the interface layer between generic GAS and `tc-hppa.c`.
- For behavior questions, map each macro here to its implementation in `tc-hppa.c`; this file tells you which backend entry points matter most.
- Pay special attention to the ELF-only DWARF and symbol-type macros if investigating debug info or `millicode` symbol semantics.
