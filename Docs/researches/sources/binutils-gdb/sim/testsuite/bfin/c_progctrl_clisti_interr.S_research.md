# Research: sources/binutils-gdb/sim/testsuite/bfin/c_progctrl_clisti_interr.S

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_progctrl_clisti_interr.S`
Timer-interrupt masking test for `CLI`/`STI`. It programs timer MMRs with helper macros `WR_MMR`/`RD_MMR`, leaves interrupts disabled while the timer runs, confirms no handler-visible service occurred, then reenables events. Integration role is precise interrupt-mask semantics under an operating-mode simulator; risk is timing sensitivity, hence the many `NOP`s and `CSYNC`s.
