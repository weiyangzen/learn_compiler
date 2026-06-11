# Research: sources/binutils-gdb/gas/config/tc-rl78.h

Source group: `group-000196-0cf0767d0c6d`
Grouped report: `Docs/researches/groups/group-000196-0cf0767d0c6d_research.md`

## `sources/binutils-gdb/gas/config/tc-rl78.h`
Purpose: Target hook configuration for wiring the RL78 backend into generic GAS behavior.

Important symbols/configuration:
- Declares target identity: `TC_RL78`, `TARGET_ARCH bfd_arch_rl78`, `TARGET_FORMAT "elf32-rl78"`, little-endian data/output.
- Hooks RL78-specific implementations into GAS:
  - `md_relax_frag rl78_relax_frag`
  - `TC_FRAG_TYPE struct rl78_bytesT *`
  - `TC_FRAG_INIT rl78_frag_init`
  - `TC_CONS_FIX_NEW rl78_cons_fix_new`
  - `HANDLE_ALIGN rl78_handle_align`
  - `elf_tc_final_processing rl78_elf_final_processing`
- Forces relocation preservation in code/debug sections with `TC_FORCE_RELOCATION`, `TC_FORCE_RELOCATION_SUB_SAME`, `TC_LINKRELAX_FIXUP`.
- Enables relocation expansion support (`RELOC_EXPANSION_POSSIBLE`, `MAX_RELOC_EXPANSION 8`).

Dependencies:
- Expects types/functions from `tc-rl78.c` plus generic GAS concepts like `fragS`, `fixS`, `expressionS`, `segT`.

Integration role:
- Defines assembler-wide semantics for RL78: local labels, classic numeric constants, `. - foo` diff expressions, fixed DWARF advance-PC handling, and special relocation policy for linker relaxation.

Risks:
- Several behaviors hinge on global `linkrelax`; preserving relocations in code/debug sections trades object size for relaxation correctness.
- `TC_FORCE_RELOCATION_SUB_LOCAL` is hardwired to `1`, so generic folding opportunities are intentionally disabled.

Study notes:
- Read alongside `tc-rl78.c`; this header explains why same-section symbol adjustments are intentionally suppressed.
