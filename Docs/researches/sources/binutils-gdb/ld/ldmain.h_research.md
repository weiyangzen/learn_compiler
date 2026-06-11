# Research: sources/binutils-gdb/ld/ldmain.h

Source group: `group-000496-d8107d8f61b5`
Grouped report: `Docs/researches/groups/group-000496-d8107d8f61b5_research.md`

## `sources/binutils-gdb/ld/ldmain.h`
- Purpose: extern declarations and small policy macros shared from `ldmain.c`.
- Important symbols: exports global runtime state (`program_name`, `ld_sysroot`, `link_info`, `verbose`, `output_filename`, etc.) plus helpers like `add_ysym`, `add_wrap`, `add_ignoresym`, `add_keepsyms_file`, `track_dependency_files`.
- Configuration macros: relaxation state is encoded in `link_info.disable_target_specific_optimizations`; macros such as `RELAXATION_ENABLED_BY_USER`, `DISABLE_RELAXATION`, `ENABLE_RELAXATION` hide that encoding.
- Dependencies: depends on `struct bfd_link_info` and `SUPPORT_ERROR_HANDLING_SCRIPT`.
- Integration role: convenience access point for modules that need linker-global policy or to flip relaxation due to errors.
- Risks/study notes: the relaxation macros are semantically important and non-obvious; the integer encoding has more than boolean meaning.
