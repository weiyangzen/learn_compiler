# Research: sources/binutils-gdb/gas/config/tc-mt.h

Source group: `group-000191-0a32bf8a67ed`
Grouped report: `Docs/researches/groups/group-000191-0a32bf8a67ed_research.md`

## `sources/binutils-gdb/gas/config/tc-mt.h`
Purpose: target header wiring GAS generic machinery to the MT CGEN-based backend.

Important symbols/configuration:
- `TARGET_ARCH bfd_arch_mt`, `TARGET_FORMAT "elf32-mt"`, `TARGET_BYTES_BIG_ENDIAN 1`.
- `DWARF2_LINE_MIN_INSN_LENGTH 4`: all MT instructions are 32-bit aligned/fixed-width for line mapping.
- `LOCAL_LABELS_FB 1`, `DIFF_EXPR_OK`, `WORKING_DOT_WORD`.
- `LITERAL_PREFIXPERCENT_BIN`: target-specific numeric literal syntax knob.
- Hooks/delegation: `md_apply_fix mt_apply_fix`, `MD_PCREL_FROM_SECTION`, `tc_gen_reloc gas_cgen_tc_gen_reloc`, `md_operand gas_cgen_md_operand`, `TC_FORCE_RELOCATION`, `tc_fix_adjustable`.

Dependencies:
- Pairs with `tc-mt.c` and CGEN support code.

Integration role:
- Declares MT as a CGEN-managed ELF backend with big-endian output and fixed 4-byte instruction granularity.

Risks:
- Because relocation generation is delegated to `gas_cgen_tc_gen_reloc`, backend-specific relocation correctness depends on the operand typing and `md_cgen_lookup_reloc()` behavior in `tc-mt.c`.
- Fixed 4-byte instruction assumptions are embedded at the header level.

Study notes:
- Compared with MSP430/Moxie, this header is minimal because most heavy lifting is pushed into CGEN and generic GAS hooks.
