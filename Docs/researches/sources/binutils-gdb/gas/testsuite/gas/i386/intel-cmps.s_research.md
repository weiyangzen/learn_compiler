# Research: sources/binutils-gdb/gas/testsuite/gas/i386/intel-cmps.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/intel-cmps.s`
Purpose: Intel-syntax parser coverage for `cmps*` string instructions across 16/32/64-bit conditional assembly cases and optional explicit operands/segment overrides. Important symbols/config: `.ifdef x86_16/x86_64`, aliases `adi`/`asi`, `es:` and `fs:` prefixes; integration role: checks how GAS accepts explicit source/destination forms for implicit string ops in Intel syntax; risks/study notes: most forms are semantically redundant, so the parser’s tolerance and normalization rules are the key focus.
