# Research: sources/binutils-gdb/sim/d10v/local.mk

Source group: `group-000609-88c53c13d903`
Grouped report: `Docs/researches/groups/group-000609-88c53c13d903_research.md`

## `sources/binutils-gdb/sim/d10v/local.mk`
Purpose: Automake fragment for building the D10V simulator and its generated sources.

Important symbols/configuration: `libsim.a` is assembled from `interp.o`, generated/common objects, hardware device objects, `endian.o`, `sim-resume.o`, `simops.o`, and `table.o`. `gencode` is declared as a build-time tool and used to produce `simops.h` and `table.c`. `modules.c` is generated after build outputs exist. `run` links `nrun.o`, `libsim.a`, and common simulator libs.

Dependencies: Relies on top-level make variables like `SIM_NEW_COMMON_OBJS`, `SIM_HW_DEVICES`, `LINK_FOR_BUILD`, and `COMPILE_FOR_BUILD`. It explicitly compiles `../opcodes/d10v-opc.c` for the generator.

Integration role: Encodes the target’s codegen pipeline: opcode metadata is generated before compiling the main simulator. It also overrides wildcard/module handling so the correct target-local `modules.c` is used.

Risks: Generated-file ordering matters; stale `simops.h`/`table.c` can mislead manual inspection. The split between host-build (`gencode`) and target-build objects is nontrivial and easy to break when changing build rules.

Study notes: This file explains why `gencode.c`, `simops.h`, and `table.c` exist and why D10V has both generated and handwritten execution code.
