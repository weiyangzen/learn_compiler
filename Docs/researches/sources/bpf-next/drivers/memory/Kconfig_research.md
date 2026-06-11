# Research: sources/bpf-next/drivers/memory/Kconfig

Source group: `group-002273-df6befc6695c`
Grouped report: `Docs/researches/groups/group-002273-df6befc6695c_research.md`

## `sources/bpf-next/drivers/memory/Kconfig`
Purpose: Kconfig menu for memory-controller and memory-bus related drivers.

Important symbols/configuration:
- Top-level `menuconfig MEMORY`.
- Core hidden symbol `DDR`, selected by DDR-controller users such as `TI_EMIF`.
- Driver options include `ARM_PL172_MPMC`, `ATMEL_EBI`, `BRCMSTB_DPFE`, `BRCMSTB_MEMC`, `TI_AEMIF`, `TI_EMIF`, `OMAP_GPMC`, `TI_EMIF_SRAM`, `FPGA_DFL_EMIF`, `STM32_OMM`, etc.
- Some options select helper subsystems (`MFD_SYSCON`, `MFD_ATMEL_SMC`, `REGMAP_MMIO`, `RESET_CONTROLLER`, `GPIOLIB`).
- Includes submenus via `source "drivers/memory/samsung/Kconfig"` and `source "drivers/memory/tegra/Kconfig"`.

Dependencies/integration:
- Encodes architecture/DT/COMPILE_TEST gating for each memory driver.
- Directly controls objects built by `drivers/memory/Makefile`.

Risks:
- Several drivers are `default ARCH_*`; enabling via architecture defaults can pull in platform-specific memory behavior unexpectedly.
- Help text shows some drivers are required for PM/runtime-critical flows (`TI_EMIF_SRAM`), so config mistakes can break suspend/resume.

Study notes:
- Useful for understanding which objects in this subtree are optional platform drivers vs shared support.
