# Research: sources/binutils-gdb/gas/config/tc-or1k.h

Source group: `group-000193-564b60ec9b9a`
Grouped report: `Docs/researches/groups/group-000193-564b60ec9b9a_research.md`

## `sources/binutils-gdb/gas/config/tc-or1k.h`
Purpose: target header configuring OR1K GAS behavior, target identity, fixup hooks, DWARF defaults, and ELF finalization.

Important symbols/configuration:
- `TARGET_ARCH bfd_arch_or1k`, `TARGET_FORMAT "elf32-or1k"`, `TARGET_BYTES_BIG_ENDIAN 1`.
- `DIFF_EXPR_OK`, `WORKING_DOT_WORD`, `MD_APPLY_SYM_VALUE(FIX) 0`.
- `md_apply_fix` is redirected to `or1k_apply_fix`; `tc_fix_adjustable` to `or1k_fix_adjustable`.
- `MD_PCREL_FROM_SECTION` uses `md_pcrel_from_section`.
- DWARF config: `TARGET_USE_CFIPOP`, `DWARF2_CIE_DATA_ALIGNMENT -4`, return column `9`, min instruction length `4`.
- `md_single_noop_insn "l.nop"`.

Dependencies:
- GAS expects these macros to shape generic fixup/CFI/relax behavior.
- Declared functions are implemented in `tc-or1k.c`.

Integration role:
- Bridges CGEN-driven instruction handling with ELF and DWARF conventions for OR1K.
- Makes the backend ELF-focused and big-endian by default.

Risks:
- Header promises generic relax support via `md_relax_table`, but the `.c` implementation for frag conversion is incomplete.
- Any mismatch between CGEN encoding assumptions and these fixed target macros would surface as linker/debug info issues rather than parse failures.

Study notes:
- Most interesting pieces are ABI-facing: pcrel origin, TLS-fix adjustability, ELF flags, and DWARF frame defaults.
