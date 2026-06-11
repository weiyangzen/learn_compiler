# Research: sources/binutils-gdb/gas/testsuite/gas/arc/tfpx.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/tfpx.s`
Purpose: TFPX/DPFP register-name and opcode coverage. Important symbols/config: AUX register aliases `d1h/d1l/d2h/d2l`, then `dadd*`, `dexcl*`, `dmul*`, `dsub*`. Dependencies: double-precision FP extension and AUX alias tables. Integration role: checks uncommon instruction family and associated control registers. Risks/study: mostly disassembly/encoding smoke coverage.
