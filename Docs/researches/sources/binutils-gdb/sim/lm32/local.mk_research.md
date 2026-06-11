# Research: sources/binutils-gdb/sim/lm32/local.mk

Source group: `group-000619-fd996f31d0fb`
Grouped report: `Docs/researches/groups/group-000619-fd996f31d0fb_research.md`

## `sources/binutils-gdb/sim/lm32/local.mk`
Purpose: Automake fragment describing how the LM32 simulator library, runner, generated files, and hardware-device objects are built.

Important symbols/configuration: `libsim.a` pulls in generated CGEN objects (`arch.o`, `cpu.o`, `decode.o`, `sem.o`, `mloop.o`, `model.o`) plus handwritten support (`lm32.o`, `sim-if.o`, `traps.o`, `user.o`) and device models (`lm32cpu`, `lm32timer`, `lm32uart`). `stamp-mloop` invokes `$(CGEN_GEN_MLOOP)` with `-mono -fast -pbb -switch sem-switch.c -cpu lm32bf`. `cgen-cpu-decode` regenerates `cpu.h`, `sem.c`, `sem-switch.c`, `model.c`, `decode.c`, `decode.h`.

Dependencies: Automake variables, CGEN generator scripts, `genmloop.sh`, and common sim build infrastructure.

Integration role: authoritative build recipe tying together generated and handwritten LM32 simulator pieces.

Risks: generated artifacts are numerous and tightly coupled; build behavior changes materially with `--disable-cgen-maint`; `sem-switch.c` and `mloop.c` are generator outputs, so patching them manually is not durable.

Study notes: `%C%_SIM_EXTRA_HW_DEVICES = lm32cpu lm32timer lm32uart` is the visible hook that adds the handwritten peripherals into the build.
