# Research: sources/binutils-gdb/gas/testsuite/gas/i386/intel-suffix.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/intel-suffix.s`
Purpose: Intel-syntax coverage for mnemonic-suffixed rotate/shift aliases like `sald`, `rold`, `sard`, `rord`, with both three-operand and shorthand forms. Important symbols/config: labels `left` and `right`; integration role: checks parser acceptance and suffix-based width selection in Intel syntax; risks/study notes: useful for understanding GAS’s non-Intel-standard alias support.
