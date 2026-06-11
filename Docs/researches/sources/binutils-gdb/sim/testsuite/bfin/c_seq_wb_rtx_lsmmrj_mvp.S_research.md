# Research: sources/binutils-gdb/sim/testsuite/bfin/c_seq_wb_rtx_lsmmrj_mvp.S

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_wb_rtx_lsmmrj_mvp.S`
Purpose: sequencer/writeback stress for exception return via `RTX`, not just interrupt return, with deliberate illegal instruction words in handlers to force exception handling and RETX rewriting. The key symbol is `XHANDLE`, which reads `RETX`, increments multiple registers, advances the return PC by 4, and `RTX`s so the mainline observes modified values; `HWHANDLE`, `THANDLE`, `I7HANDLE`, `I8HANDLE`, and `I9HANDLE` inject `.dd 0xFFFFFFFF` to create the faulting path. Dependencies and harness are the same Blackfin operating-environment includes, but the integration role is narrower: this file validates that exception restart/skip behavior preserves intended writeback ordering around stack, jump, and MMR operations. Study note: the changed golden values versus the RTI/RTN variants are the real signal here, and the file is highly sensitive to exact fault-PC handling.
