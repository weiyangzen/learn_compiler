# Research: sources/binutils-gdb/sim/testsuite/bfin/cec-multi-pending.S

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/cec-multi-pending.S`
This file exercises multiple latched/pending interrupts against masking and nesting rules. `set_evt`, `check_cec`, and `delay` build a stepwise scenario across IVG15, IVG12, IVG9, IVG6, and IVG5, checking exact `IPEND` and `ILAT` images after each mask/unmask transition. Integration-wise it is a strong CEC state-machine test; the main risk is timing sensitivity, since the `delay` loops assume the controller reacts before software reaches the explicit fail sites.
