# Research: sources/binutils-gdb/sim/sh/local.mk

Source group: `group-000642-84c5dd1d7721`
Grouped report: `Docs/researches/groups/group-000642-84c5dd1d7721_research.md`

## `sources/binutils-gdb/sim/sh/local.mk`
Purpose: Automake fragment defining how the SH simulator library, runner, and generated sources are built.

Important symbols/configuration:
- Builds `libsim.a` from `interp.o`, generated/common device objects, and `table.o`.
- Declares generated outputs: `gencode`, `code.c`, `ppi.c`, `table.c`.
- Custom build-time toolchain rules for `gencode$(EXEEXT)` using `*_FOR_BUILD`.
- Generation rules:
  - `gencode -x > code.c`
  - `gencode -p > ppi.c`
  - `gencode -s > table.c`

Dependencies:
- Relies on common simulator make variables (`SIM_NEW_COMMON_OBJS`, `SIM_HW_DEVICES`, `SIM_COMMON_LIBS`).
- Consumes `gencode.c` as a build-time generator.

Integration role:
- Ensures generated interpreter fragments exist before `modules.c` scanning and final SH simulator build.

Risks:
- Generated `.c` files are included rather than compiled standalone; dependency mistakes can create stale interpreter code.
- Cross-build correctness depends on using the build machine compiler for `gencode`.

Study notes:
- This file explains why `interp.c` includes `code.c`/`ppi.c` and where `table.c` comes from.
