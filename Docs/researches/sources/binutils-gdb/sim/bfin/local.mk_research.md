# Research: sources/binutils-gdb/sim/bfin/local.mk

Source group: `group-000597-142fb4819ee4`
Grouped report: `Docs/researches/groups/group-000597-142fb4819ee4_research.md`

## `sources/binutils-gdb/sim/bfin/local.mk`
- Purpose: Automake fragment for building the Blackfin simulator library, runner, devices, and generated fixed-code header.
- Important symbols/configuration: `AM_CPPFLAGS_%C% = $(SDL_CFLAGS)`; `%C%_SIM_EXTRA_HW_DEVICES` enumerates extra device objects including `bfin_wdog`, `bfin_wp`, and `eth_phy`; the `linux-fixed-code.h` rule assembles `linux-fixed-code.s`, disassembles it with target `objdump`, and rewrites bytes into a C array.
- Dependencies: common sim build variables, target-specific assembler/objdump variables, and maintainer-mode regeneration (`@MAINT@`).
- Integration role: ties this subdirectory into the broader simulator build and ensures generated binary ABI support files are kept in sync when maintainers rebuild.
- Risks: the fixed-code regeneration depends on target toolchain availability and a disassembly-to-header text transform; since the rule is maintainer-gated, non-maintainer builds may rely on checked-in generated output even if the assembly changes.
- Study notes: `modules.c` is marked `nodist` and wildcard overrides avoid accidentally pulling the common version.
