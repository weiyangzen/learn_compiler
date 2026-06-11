# Research: sources/binutils-gdb/config/gxx-include-dir.m4

Source group: `group-000166-f214822fe980`
Grouped report: `Docs/researches/groups/group-000166-f214822fe980_research.md`

## `sources/binutils-gdb/config/gxx-include-dir.m4`
Purpose: compute installed libstdc++ header directory layout.

Important symbols/configuration: `TL_AC_GXX_INCLUDE_DIR`; sets `gxx_include_dir` and `libstdcxx_incdir` from `--with-gxx-include-dir`, `--enable-version-specific-runtime-libs`, `gcc_version`, `with_cross_host`, `target_alias`. Dependencies: surrounding configure must establish those variables. Integration role: standardizes where libstdc++ headers are installed for native vs cross layouts. Risks/study notes: install path policy is encoded here, so it must stay in sync with gcc/libstdc++ subdirs as the comment notes.
