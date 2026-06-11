# Research: sources/binutils-gdb/gas/testsuite/gas/i386/noreg64.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/noreg64.s`
Purpose: huge 64-bit implicit-operand corpus with macros controlling `DATA16`, `REX64`, and width-specific inclusion. Important symbols/config: macros `pfx`, `pfx16`, `pfx64`, label `noreg`, includes legacy/system/string/FPU/TLS-like and APX-adjacent mnemonics; integration role: core regression for operand-default and mode-prefix behavior in x86-64; risks/study notes: study the macro guards first, since they explain why some forms only appear in certain width contexts.
