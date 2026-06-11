# Research: sources/binutils-gdb/sim/testsuite/pru/dmem-zero-trap.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/pru/dmem-zero-trap.s`
Purpose: validates the same null DMEM access as `dmem-zero-pass.s`, but under `# sim: --error-null-deref` it must fault with the declared output. Important configuration is entirely in test metadata comments (`# xerror`, `# output`) plus the same `lbbo` sequence. Integration role is negative-path simulator option coverage; risk is that the assembly body alone does not distinguish pass/trap behavior, so the harness metadata is part of the executable spec.
