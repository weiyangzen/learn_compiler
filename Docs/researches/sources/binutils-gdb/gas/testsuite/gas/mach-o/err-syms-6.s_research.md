# Research: sources/binutils-gdb/gas/testsuite/gas/mach-o/err-syms-6.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mach-o/err-syms-6.s`
Darwin x86_64 variant of indirect-symbol errors: the section types themselves are invalid, and each `.indirect_symbol` then also errors for being outside a valid stub/pointer section. It layers multiple expected diagnostics on one file. Study note: this separates “bad section kind” from “bad directive context” on a target that lacks those classic Mach-O section forms.
