# Research: sources/bpf-next/drivers/gpio/gpio-imx-scu.c

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-imx-scu.c`
- Purpose: exposes a small fixed set of SCU-managed i.MX8 board resources as output GPIOs via SCU firmware calls.
- Important symbols/configuration: `scu_rsrc_arr[]` maps 8 GPIO offsets to `IMX_SC_R_BOARD_R*`; `imx_scu_gpio_get()`/`set()` call `imx_sc_misc_get_control()` and `imx_sc_misc_set_control()` under a mutex; `get_direction()` always reports output.
- Dependencies/integration: OF platform driver (`fsl,imx8qxp-sc-gpio`); depends on IMX SCU IPC handle acquisition and firmware resource-manager APIs rather than MMIO.
- Risks/study notes: no direction switching or IRQ support; offset space is strictly bounded by the static resource array; failures come back as firmware transport/control errors, not raw register state.
