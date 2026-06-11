# Research: sources/binutils-gdb/gas/testsuite/gas/arc/textauxregister-1.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/textauxregister-1.s`
Purpose: `.extAuxRegister` definition coverage with large/negative numbers. Important symbols/config: user-defined `myreg1`, `myreg2`, then `lr` uses. Dependencies: extension pseudo-op, signed/immediate parsing, AUX name injection. Integration role: confirms custom AUX names become usable immediately. Risks/study: negative numeric definition is the interesting edge.
