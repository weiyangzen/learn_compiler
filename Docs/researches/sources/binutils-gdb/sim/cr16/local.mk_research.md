# Research: sources/binutils-gdb/sim/cr16/local.mk

Source group: `group-000603-7605deff2200`
Grouped report: `Docs/researches/groups/group-000603-7605deff2200_research.md`

## `sources/binutils-gdb/sim/cr16/local.mk`
Purpose: Automake fragment for the CR16 simulator, defining sources, generated artifacts, build-only tools, and custom build rules. Important configuration includes `libsim.a` composition, generated `simops.h`/`table.c`, the build-time `gencode` program linked against `cr16-opc.o`, and the dependency on `%D%/hw-config.h`. Dependencies are the common simulator objects/macros (`SIM_NEW_COMMON_OBJS`, `SIM_HW_DEVICES`, `SIM_COMPILE`, `LINK_FOR_BUILD`, `COMPILE_FOR_BUILD`) plus `../opcodes/cr16-opc.c`. Integration role: it ties together handwritten runtime code with generated decode tables; risks are stale generated files, host-vs-target compiler mismatches for `gencode`, and fragile override rules around `modules.c`.
