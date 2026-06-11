# Research: sources/binutils-gdb/config/unwind_ipinfo.m4

Source group: `group-000167-d49da3a65c18`
Grouped report: `Docs/researches/groups/group-000167-d49da3a65c18_research.md`

## `sources/binutils-gdb/config/unwind_ipinfo.m4`
Defines `GCC_CHECK_UNWIND_GETIPINFO`, deciding whether `_Unwind_GetIPInfo` should be treated as available without doing a link test. It adds `--with-system-libunwind`, picks a default for `with_system_libunwind` from `target`, then uses target-pattern heuristics to set `have_unwind_getipinfo`, notably disabling it for IA-64 system libunwind and older Darwin targets. This is integration glue for runtime unwinder feature selection in components that cannot easily link-test during configure. The main risk is that correctness is target-default driven rather than empirically verified.
