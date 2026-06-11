# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/arm-disp-step.S

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/arm-disp-step.S`
Rich ARM/Thumb displaced-stepping fixture covering calls/returns, plain branches, `ldr [pc]`, `ldm/stm` with `pc`, literal loads, `cbz/cbnz`, `adr`, `pop {pc}`, `str pc`, and `add rn, pc`, with many named labels marking expected stop sites. It is conditionalized on `__thumb__` and `__thumb2__`, so one source feeds multiple ISA variants. Integration role is broad debugger single-step validation over PC-relative and control-transfer corner cases. Study note: named labels like `test_pop_pc_*_right/wrong` encode correctness expectations directly in control flow.
