# Research: sources/binutils-gdb/sim/testsuite/common/local.mk

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/common/local.mk`
Automake fragment wiring the common simulator self-tests: declares extra build tools (`bits-gen`, `fpu-tst`), build-time test executables (`bits32m0`, `bits32m31`, `bits64m0`, `bits64m63`, `alu-tst`), host-build CPP flags, custom build rules, and generated-file cleanup. Integration-wise this shows how generated C tests are assembled and which tests run under `check`.
