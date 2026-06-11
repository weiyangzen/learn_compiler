# Research: sources/bpf-next/drivers/i2c/i2c-slave-testunit.c

Source group: `group-001917-917248caca0d`
Grouped report: `Docs/researches/groups/group-001917-917248caca0d_research.md`

## `sources/bpf-next/drivers/i2c/i2c-slave-testunit.c`
- Purpose: slave-mode test device that accepts register-style commands and asynchronously triggers various bus behaviors for exercising the stack.
- Important symbols: command enum `testunit_cmds`, state struct `testunit_data`, main callback `i2c_slave_testunit_slave_cb()`, worker `i2c_slave_testunit_work()`, alternate SMBALERT callback `i2c_slave_testunit_smbalert_cb()`.
- Configuration/data flow: four writable registers define command, payload, and delay; `STOP` after four bytes schedules deferred work; read behavior depends on command and in-process state.
- Dependencies: slave-core registration, workqueues, optional GPIO for SMBALERT request simulation, and regular master-side `i2c_transfer()` for generated traffic.
- Integration role: targeted test harness for host-notify, block-proc-call style behavior, repeated-start version reads, SMBALERT, and generic read transactions.
- Risks: the flag handling uses `test_bit(TU_FLAG_IN_PROCESS | TU_FLAG_NACK, ...)`, which treats the ORed value as one bit index rather than “either bit set”; that is worth reviewing closely as a likely bug or at least suspicious logic.
- Study notes: this file is useful for understanding expected slave callback sequencing because it encodes behavior on every `I2C_SLAVE_*` event and then drives follow-up master actions in a worker.
