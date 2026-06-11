# Research: sources/bpf-next/arch/arc/kernel/setup.c

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/kernel/setup.c`
`setup.c` is the main architecture bring-up file: it stores boot ABI globals, holds `_current_task[]`, describes CPU feature reporting, validates hardware-vs-config options, parses U-Boot arguments and DT selection, runs `setup_arch()`, initializes clocks/timers, and exposes `/proc/cpuinfo`. It depends on nearly every ARC subsystem: DT, SMP, MMU, caches, interrupts, unwind, clocks, and machine descriptors. Integration role is top-level architecture initialization and CPU topology registration. Risks: feature sanity checks can panic on config/hardware mismatch, and boot-argument/DT validation is security- and boot-critical.
