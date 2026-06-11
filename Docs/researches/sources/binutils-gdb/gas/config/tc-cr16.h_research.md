# Research: sources/binutils-gdb/gas/config/tc-cr16.h

Source group: `group-000178-9e3acfebfd79`
Grouped report: `Docs/researches/groups/group-000178-9e3acfebfd79_research.md`

## `sources/binutils-gdb/gas/config/tc-cr16.h`
Purpose: CR16 target configuration header wiring the backend into generic GAS/BFD infrastructure.

Important symbols/configuration:
- Target identity: `TARGET_FORMAT "elf32-cr16"`, `TARGET_ARCH bfd_arch_cr16`, little-endian via `TARGET_BYTES_BIG_ENDIAN 0`.
- Relocation/relaxation hooks: `TC_GENERIC_RELAX_TABLE`, `TC_FORCE_RELOCATION`, `TC_LINKRELAX_FIXUP`, `TC_CONS_FIX_NEW`.
- Codegen conventions: `WORKING_DOT_WORD`, `LOCAL_LABEL_PREFIX '.'`, `DWARF2_LINE_MIN_INSN_LENGTH 2`.
- Alignment/integrity: `md_frag_check` enforces 2-byte instruction alignment.
- GOT naming: `GLOBAL_OFFSET_TABLE_NAME "_GLOBAL_OFFSET_TABLE_"`.

Dependencies:
- Expects `cr16_force_relocation` and `cr16_cons_fix_new` from `tc-cr16.c`.
- Ties into generic GAS macros for fixup adjustment and frag validation.

Integration role:
- Declares that CR16 uses assembler/linker relaxation and wants relocations preserved instead of adjusted away.
- Overrides `.cons` relocation creation so CR16-specific numeric relocations are emitted.

Risks:
- `tc_fix_adjustable(fixP) 0` is intentionally conservative; changing it would affect linker-relax correctness.
- `TC_LINKRELAX_FIXUP` only fixes alloc+code sections, so debug/non-code behavior depends on `md_apply_fix` in the C file.

Study notes:
- This file is small but defines the contract the generic assembler uses to invoke CR16 behavior.
- Good starting point for understanding why CR16 code sections are treated specially during relaxation.
