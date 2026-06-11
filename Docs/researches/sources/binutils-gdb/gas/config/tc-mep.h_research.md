# Research: sources/binutils-gdb/gas/config/tc-mep.h

Source group: `group-000188-d78ae39e4a77`
Grouped report: `Docs/researches/groups/group-000188-d78ae39e4a77_research.md`

## `sources/binutils-gdb/gas/config/tc-mep.h`

- Purpose: target configuration header wiring GAS generic machinery to the MeP backend in `tc-mep.c`.
- Important configuration:
  - Declares the target as `TC_MEP`, sets `TARGET_ARCH` to `bfd_arch_mep`, and chooses output format dynamically with `TARGET_FORMAT` based on `target_big_endian`.
  - Enables complex reloc expressions with `OBJ_COMPLEX_RELC` and raises CGEN fixup capacity with `GAS_CGEN_MAX_FIXUPS 10`.
  - Defines VLIW-related constants: `CORE`, `VLIW`, `MAX_PARALLEL_INSNS`, `VTEXT_SECTION_NAME`.
- Integration hooks:
  - Redirects generic GAS callbacks/macros to MeP implementations: `md_apply_fix`, `MD_PCREL_FROM_SECTION`, `tc_frob_file`, `tc_fix_adjustable`, `TC_FORCE_RELOCATION`, `md_relax_frag`, `md_prepare_relax_scan`, `md_flush_pending_output`, `tc_unrecognized_line`, `md_cleanup`.
  - `TC_START_LABEL` forces pending VLIW output to flush before label definition, preventing bundles from leaking across labels.
  - ELF special section support is declared through `md_elf_section_letter`, `md_elf_section_flags`, and `ELF_TC_SPECIAL_SECTIONS` for `.vtext`.
- Risks:
  - Macro wiring is dense; small changes in callback names or required semantics can desynchronize generic GAS expectations from MeP-specific behavior.
  - `TARGET_FORMAT` depends on a mutable global endian flag, so option-order or initialization mistakes would affect object format selection.
- Study notes:
  - Treat this file as the ABI between generic GAS and the MeP backend.
  - The obsolete-looking `EXP_PAR_INSN` enum appears unused in the visible implementation, so it may be historical scaffolding.
