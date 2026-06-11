# Research: sources/bpf-next/arch/mips/econet/init.c

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/econet/init.c`
Purpose: minimal DT-driven platform bring-up for EcoNet EN75xx. Key symbols: `hw_reset()`, `prom_init()`, `plat_mem_setup()`, `device_tree_init()`, `get_system_type()`, `arch_init_irq()`, `plat_time_init()`. Dependencies/integration: configures early 8250 printk at fixed UART MMIO, resets via `CR_AHB_RSTCR`, obtains DT via `get_fdt()`, initializes IRQs with `irqchip_init()`, and clocks with `of_clk_init()/timer_probe()`. Risks/study: boot hard-panics if no DTB is present; most platform knowledge is fixed-address MMIO rather than discovered.
