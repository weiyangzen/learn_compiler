# Research: sources/binutils-gdb/gas/testsuite/gas/mach-o/err-sections-1.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mach-o/err-sections-1.s`
Negative Darwin/x86_64 test using `.section __a,__b,symbol_stubs...` and related section types that the comments say are invalid for this target. The `dg-error` directives are the important configuration here, binding expected diagnostics to exact lines. Study note: it tests target-specific rejection of section-type keywords embedded in `.section`.
