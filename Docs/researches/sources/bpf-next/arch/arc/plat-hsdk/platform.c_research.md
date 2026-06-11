# Research: sources/bpf-next/arch/arc/plat-hsdk/platform.c

Source group: `group-000683-c8ad286fa701`
Grouped report: `Docs/researches/groups/group-000683-c8ad286fa701_research.md`

## `sources/bpf-next/arch/arc/plat-hsdk/platform.c`
Purpose: HSDK early platform initialization covering AXI bridge/aperture setup, optional DMAC coherency retuning plus DT property patching, SDIO clock divider adjustment, and GPIO interrupt pass-through wiring. Important symbols are `arc_hsdk_axi_dmac_coherent`, `hsdk_enable_gpio_intc_wire`, `hsdk_tweak_node_coherency`, `hsdk_init_memory_bridge_axi_dmac`, `hsdk_init_memory_bridge`, `hsdk_init_early`, and the `MACHINE_START` descriptor. Dependencies are FDT mutation APIs, many board-specific CREG register layouts, MMIO programming, and global boot DT state `initial_boot_params`. Integration role: this is the SoC/board early-boot policy layer that aligns hardware bridge routing with Linux’s DMA coherency model before device enumeration. Risks/study notes: coherency setup spans both DT mutation and hardware register mutation, so failure in one without the other would be dangerous; the code explicitly avoids bridge changes if DT tweaking fails.
