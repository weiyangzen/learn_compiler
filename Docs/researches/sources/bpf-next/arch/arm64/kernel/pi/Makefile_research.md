# Research: sources/bpf-next/arch/arm64/kernel/pi/Makefile

Source group: `group-000732-2e5630910e6e`
Grouped report: `Docs/researches/groups/group-000732-2e5630910e6e_research.md`

## `sources/bpf-next/arch/arm64/kernel/pi/Makefile`
Purpose: build rules for the position-independent early-boot (`pi`) objects used before the full kernel runtime environment exists. Important configuration choices strip ftrace/SCS/LTO, force `-fpie -ffreestanding`, disable stack protector/unwind tables, and prefix symbols/sections when objcopying `.pi.o` outputs. Dependencies include a host utility `relacheck`, shared `lib/*.c` objects repackaged into `__pi_*`, and config-conditional objects like `relocate.pi.o` and `kaslr_early.pi.o`. Integration role: this makefile enforces the special code-generation constraints required by the early MMU-off startup environment. Risks are toolchain-sensitivity and silent breakage if new compiler flags reintroduce absolute references or unsupported instrumentation. Study notes: the `piobjcopy` + `relacheck` path is the core mechanism ensuring startup-safe objects.
