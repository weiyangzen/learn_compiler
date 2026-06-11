# Research: sources/binutils-gdb/gas/testsuite/gas/arm/iwmmxt-bad.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/iwmmxt-bad.s`
Purpose: negative Intel Wireless MMX register-class test. Important symbols/config: illegal `wldrw/wstrw` with `wcgr0`, bad `tmcr wibble`, unknown register names. Dependencies: iWMMXt register namespace/type validation. Integration role: rejects wrong register banks for load/store/control ops. Risks/study: concise.
