# Research: sources/binutils-gdb/gas/config/tc-s12z.h

Source group: `group-000196-0cf0767d0c6d`
Grouped report: `Docs/researches/groups/group-000196-0cf0767d0c6d_research.md`

## `sources/binutils-gdb/gas/config/tc-s12z.h`
Purpose: Target configuration header for the S12Z backend.

Important symbols/configuration:
- Declares big-endian target bytes, target arch/mach/format through functions from `tc-s12z.c`.
- Enables Motorola-style syntax without mandatory pseudo-op dot: `NO_PSEUDO_DOT 1`.
- Hooks target-specific behavior:
  - `tc_init_after_args s12z_init_after_args`
  - `md_relax_frag` chooses generic `relax_frag` only for same-segment symbol frags, otherwise `s12z_relax_frag`
  - `TC_FORCE_RELOCATION tc_s12z_force_relocation`
  - `tc_fix_adjustable tc_s12z_fix_adjustable`
  - `elf_tc_final_processing s12z_elf_final_processing`
- Debug/addressing config: `DWARF2_ADDR_SIZE(bfd) 4`, `DWARF2_LINE_MIN_INSN_LENGTH 1`.
- Explicitly states `MD_APPLY_SYM_VALUE(FIX) 0`, meaning `md_apply_fix` sees values without implicit symbol addition.

Dependencies:
- Depends on target functions from `tc-s12z.c` and generic GAS relax/fix infrastructure.

Integration role:
- Encodes the policy that GAS generic relaxation is only appropriate for same-segment symbol cases; everything else is delegated to the S12Z backend.
- Sets listing layout and keeps pseudo-op and relocation behavior aligned with Motorola-family syntax expectations.

Risks:
- `md_parse_long_option` is mapped to `s12z_parse_long_option`, but no such function is visible in the provided C file; that linkage likely comes from elsewhere or is a missing/legacy interface point worth verifying.
- The header promises generic relax-table integration (`TC_GENERIC_RELAX_TABLE md_relax_table`), but the visible table is empty, reinforcing that relaxation support may be incomplete.

Study notes:
- Read this as the contract for how much of GAS is generic vs. delegated; for S12Z, many defaults are overridden, but actual relax support in the C file is minimal.
