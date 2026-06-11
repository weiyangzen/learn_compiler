# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-entry-value.cc

Source group: `group-000368-90098d1c79c1`
Grouped report: `Docs/researches/groups/group-000368-90098d1c79c1_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-entry-value.cc`
Purpose: large C++ source designed to generate many optimized call-site and entry-value corner cases. Important symbols: arithmetic/tail-call chain `a/b/c/d/e`, label-only `locexpr`, ambiguous propagation `amb_a..amb_z`, recursive `self/self2`, wide mixed-ABI `stacktest`, by-reference `reference`, helper producers `datap/data/data2`, and breakpoint labels `breakhere*` inserted with inline asm. Dependencies: ordinary C++ plus aggressive compiler optimization to emit GNU call-site metadata. Integration role: semantic master testcase for entry values across registers, stack slots, references, missing data values, tail calls, and value validity changes. Risks/study notes: many locals exist only to shape DWARF; debugger expectations must be read together with the paired assembly.
