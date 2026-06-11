# Research: sources/binutils-gdb/gas/testsuite/gas/d10v/instruction_packing-001.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/d10v/instruction_packing-001.s`
Purpose: packing/slotting test that sequences control-flow instructions with adjacent `ldi` to check how GAS inserts or preserves packing. Labels `L0/L1` break the sequences. Study note: branch/control instructions here are the packing hazard.
