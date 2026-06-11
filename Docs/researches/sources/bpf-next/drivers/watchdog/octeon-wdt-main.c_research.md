# Research: sources/bpf-next/drivers/watchdog/octeon-wdt-main.c

Source group: `group-003515-450f3ebdba82`
Grouped report: `Docs/researches/groups/group-003515-450f3ebdba82_research.md`

## `sources/bpf-next/drivers/watchdog/octeon-wdt-main.c`
Complex Cavium Octeon watchdog implementation that maintains one hardware watchdog per CPU, layers software countdown periods over a short hardware max interval, and routes late-stage failures into NMI register dumps. Key mechanisms are per-CPU `per_cpu_countdown[]`, IRQ poke handler `octeon_wdt_poke_irq()`, CPU hotplug setup, boot-vector/NMI integration, and `octeon_wdt_calc_parameters()` deriving a divisible period from the requested heartbeat. Main risks are architectural coupling to Octeon CSR/NMI machinery, many global state variables, and the fact that `start()/stop()` toggle countdown policy while hardware watchdogs are generally armed during module init/CPU online.
