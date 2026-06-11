# Research: sources/bpf-next/arch/powerpc/platforms/52xx/mpc52xx_gpt.c

Source group: `group-000841-60ba63614837`
Grouped report: `Docs/researches/groups/group-000841-60ba63614837_research.md`

## `sources/bpf-next/arch/powerpc/platforms/52xx/mpc52xx_gpt.c`
Purpose: multifunction driver for MPC52xx GPT blocks, exposing IRQ controller, GPIO controller, timer API, and optional watchdog-on-GPT0 support. Important symbols: `struct mpc52xx_gpt_priv`, irqdomain/irqchip glue (`mpc52xx_gpt_irq_*`), GPIOLIB hooks, timer APIs (`mpc52xx_gpt_start_timer`, `stop_timer`, `timer_period`), watchdog file ops/ioctl path under `CONFIG_MPC5200_WDT`, and platform probe `mpc52xx_gpt_probe()`. Dependencies include OF, platform driver core, GPIO/IRQ subsystems, watchdog miscdevice APIs, and bus-frequency lookup. Integration role: subsys init registers the platform driver early so GPIO/IRQ providers are ready before consumers; device init separately registers the watchdog node. Risks/study notes: GPT0 watchdog mode intentionally blocks ordinary timer use and may become irrevocable with `NOWAYOUT`; IRQ and GPIO can coexist only with the pin effectively used as input.
