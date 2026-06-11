# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldimmhalf_pibml.s

Source group: `group-000649-abdaa8a5b645`
Grouped report: `Docs/researches/groups/group-000649-abdaa8a5b645_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldimmhalf_pibml.s`
Purpose: full 16-bit `(X)` immediate loads across pointer, index, base, modify, and length registers, including positive, negative, and near-maximum values. Integration role is cross-register-class sign-extension coverage; study note is that readback always occurs by moving special registers into D regs, so the test targets load semantics rather than downstream address-generation behavior.
