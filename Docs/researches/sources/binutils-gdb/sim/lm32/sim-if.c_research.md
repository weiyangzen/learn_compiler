# Research: sources/binutils-gdb/sim/lm32/sim-if.c

Source group: `group-000620-0ff037925b66`
Grouped report: `Docs/researches/groups/group-000620-0ff037925b66_research.md`

## `sources/binutils-gdb/sim/lm32/sim-if.c`
LM32 simulator front door for libsim/GDB integration. `sim_open` allocates simulator state/CPU storage, sets defaults (`STATE_MODEL_NAME="lm32"`, strict alignment, big-endian target), parses args, auto-analyzes the program image, and if no memory exists at start address it infers a memory region from `.boot/.text/.data/.bss` and `_fstack`; it then opens the CGEN CPU descriptor/disassembler. `sim_create_inferior` sets the initial PC from BFD and refreshes argv/env copies for debug mode. Risk: startup depends on `_fstack` when auto-allocating memory, so binaries without that symbol fail unless the user supplies `--memory-region`.
