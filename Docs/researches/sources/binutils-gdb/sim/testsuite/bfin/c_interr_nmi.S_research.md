# Research: sources/binutils-gdb/sim/testsuite/bfin/c_interr_nmi.S

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_interr_nmi.S`
- Purpose: focuses on NMI (`RAISE 2`) and nested events issued from the NMI handler.
- Key items: `NHANDLE` mutates `R0/R1`, raises many other interrupts, pushes `(R7:0)` to the stack, and returns with `RTN`; mainline later pops and validates the saved frame.
- Integration/risk/study: this is one of the most stateful files in the set, covering RTN vs RTI behavior, nested-event accumulation, and stack correctness under NMI context.
