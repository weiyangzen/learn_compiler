# Research: sources/binutils-gdb/sim/mips/local.mk

Source group: `group-000629-fb4d28630d47`
Grouped report: `Docs/researches/groups/group-000629-fb4d28630d47_research.md`

## `sources/binutils-gdb/sim/mips/local.mk`
Automake fragment for building the MIPS simulator, including generated decoder/engine sources and multi-ISA variants.

Important symbols/configuration:
- `AM_CPPFLAGS_%C%` injects subtarget, word size, FP mode, and FP register size
- `SIM_MIPS_GEN_MODE_SINGLE`, `SIM_MIPS_GEN_MODE_M16`, `SIM_MIPS_GEN_MODE_MULTI` select generated object sets
- `BUILT_SOURCES`, `%C%_BUILD_OUTPUTS`, and `stamp-*` rules drive `igen` generation
- `%C%_SIM_EXTRA_HW_DEVICES = tx3904cpu tx3904irc tx3904tmr tx3904sio`
- `libsim.a` links `interp.o`, generated engine objects, common objects, device models, `cp1.o`, `dsp.o`, `mdmx.o`, `sim-main.o`, `sim-resume.o`

Dependencies/integration:
- Relies on `IGEN_RUN`, `.igen` ISA descriptions, `.dc` decode configs, and configure-time variables such as `SIM_MIPS_MULTI_IGEN_CONFIGS`
- Generates `itable.*`, decode/semantics/model/support/engine files, and derived run loops for MIPS16 and microMIPS

Risks:
- Build logic is mode-sensitive and order-sensitive; missing or stale generated files can break dependency resolution
- Multi-mode generation uses shell/sed templating, which is brittle to naming/layout changes
- Comments acknowledge Automake and multi-run dependency workarounds

Study notes:
- The stamp targets show exactly which generated files exist in each simulator mode
- `stamp-gen-mode-multi-run` explains how `m16run.c`/`micromipsrun.c` are templated into per-config run loops
