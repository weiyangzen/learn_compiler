# Research: sources/bpf-next/arch/sh/kernel/cpu/init.c

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/init.c`
Core per-CPU bring-up: command-line `nofpu`/`nodsp`, speculative-execution and exception-mask register init, cache purge/re-enable logic, cache-shape detection, FPU/DSP probing/disable, ASID initialization, physical-address-width detection, BIOS VBR capture, trap setup, and xstate init. This is the main architectural bootstrap path, and it is highly hardware-sensitive: cache-init ordering, raw register constants, and CPU feature flags all matter.
