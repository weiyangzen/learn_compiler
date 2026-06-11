# Research: sources/bpf-next/arch/powerpc/platforms/512x/mpc512x_shared.c

Source group: `group-000841-60ba63614837`
Grouped report: `Docs/researches/groups/group-000841-60ba63614837_research.md`

## `sources/bpf-next/arch/powerpc/platforms/512x/mpc512x_shared.c`
Purpose: shared MPC512x SoC code covering restart, DIU splash preservation/pixel clock handling, IPIC init, OF platform population, PSC FIFO partitioning, reset-module mapping, common init, and exported LocalPlus CS configuration. Important symbols: `mpc512x_restart()`, DIU helpers (`mpc512x_init_diu`, `mpc512x_setup_diu`, `mpc512x_set_pixel_clock`), `mpc512x_init_IRQ()`, `mpc512x_declare_of_platform_devices()`, PSC compat/reset compat selectors, `mpc512x_psc_fifo_init()`, lifecycle hooks `mpc512x_init_early/init/setup_arch`, and exported `mpc512x_cs_config()`. Dependencies include clocks, memblock, OF population, DIU fb ops, IPIC, and several MPC5121 register structs. Integration role: this is the central SoC layer used by all 512x board files and by the common-clock driver. Risks/study notes: DIU handling preserves bootloader framebuffer state by copying descriptors/gamma into reserved memory, which is efficient but subtle; several helpers assume compatible-node uniqueness and do not deeply validate DT properties.
