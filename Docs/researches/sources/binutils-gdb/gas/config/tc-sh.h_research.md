# Research: sources/binutils-gdb/gas/config/tc-sh.h

Source group: `group-000200-d8a333fcb3e5`
Grouped report: `Docs/researches/groups/group-000200-d8a333fcb3e5_research.md`

## `sources/binutils-gdb/gas/config/tc-sh.h`
Purpose: target contract header that binds generic GAS hooks to the SH backend implementation in `tc-sh.c`.

Important symbols/configuration: sets `TARGET_ARCH` to `bfd_arch_sh`, exposes `sh_relax`/`sh_small`, forces alignment checks through `md_cons_align`, and enables SH-specific expression optimization under ELF via `md_optimize_expr`. `HANDLE_ALIGN`, `TC_FORCE_RELOCATION`, `SWITCH_TABLE`, `MD_PCREL_FROM_SECTION`, and `TC_FX_SIZE_SLACK` define how generic GAS should treat SH fragments and fixups.

Integration role: declares per-section SH state with `TC_SEGMENT_INFO_TYPE`, routes label/data flush hooks via `tc_frob_label` and `md_flush_pending_output`, and installs `sh_frob_file` before final fixup adjustment. COFF and ELF are split with distinct target-format logic, relocation-adjustability policy, and section-alignment behavior.

ELF-specific surface: `GLOBAL_OFFSET_TABLE_NAME`, `TC_RELOC_GLOBAL_OFFSET_TABLE`, `tc_fix_adjustable`, `md_parse_name`, `TC_CONS_FIX_NEW`, `O_PIC_reloc`, and DWARF register/CFA hooks are all defined here. `TARGET_FORMAT` varies by OS target and endianness, and `elf_tc_final_processing` is delegated to `sh_elf_final_processing`.

Risks: this file is macro-dense and correctness depends on staying exactly aligned with `tc-sh.c` behavior. `SWITCH_TABLE`, `TC_FORCE_RELOCATION_*`, and `tc_fix_adjustable` encode relocation policy in preprocessor form; if they drift from `md_apply_fix` or `tc_gen_reloc`, linker-visible behavior breaks subtly.

Study notes: read this as the map of what generic GAS expects from SH. Most interesting macros point directly to the critical routines in `tc-sh.c`, so it is a useful index before reading implementation.
