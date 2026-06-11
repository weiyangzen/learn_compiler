# Research: sources/bpf-next/include/pcmcia/soc_common.h

Source group: `group-003842-83cfb21e1d25`
Grouped report: `Docs/researches/groups/group-003842-83cfb21e1d25_research.md`

## `sources/bpf-next/include/pcmcia/soc_common.h`
Purpose: SoC-specific PCMCIA socket glue between generic PCMCIA core and board/SoC low-level handlers. Important symbols: `struct soc_pcmcia_socket` wraps `struct pcmcia_socket` with clocks, GPIOs, regulators, timing arrays/resources, poll/cpufreq hooks; `struct pcmcia_low_level` is the ops table for init, state sampling, socket configure/init/suspend, timing, and optional CPU frequency callbacks. Dependencies/integration: builds directly on `pcmcia/ss.h` and Linux clk/gpio/regulator/timer infrastructure, providing the platform half consumed by generic socket code; risks are split ownership of GPIO/IRQ/resource state, duplicated status encoding (`pcmcia_state`, `status`, `cs_state`), and config-dependent behavior under `CONFIG_CPU_FREQ`; study note: compare `stat[]` indices and `configure_socket()` expectations against socket flags in `ss.h`.
