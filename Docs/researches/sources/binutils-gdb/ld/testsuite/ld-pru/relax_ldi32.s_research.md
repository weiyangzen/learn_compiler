# Research: sources/binutils-gdb/ld/testsuite/ld-pru/relax_ldi32.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-pru/relax_ldi32.s`
Large PRU relaxation testcase mixing `ldi32` to long/short symbols, constants, `%pmem`, and loop/branch offsets, plus data references to labels and PMEM expressions. Purpose is checking when `ldi32` can relax to shorter forms and how addends are handled.
