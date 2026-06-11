# Research: sources/bpf-next/drivers/net/can/c_can/c_can_platform.c

Source group: `group-002354-129974be30df`
Grouped report: `Docs/researches/groups/group-002354-129974be30df_research.md`

## `sources/bpf-next/drivers/net/can/c_can/c_can_platform.c`
- Purpose: platform-bus wrapper for C_CAN/D_CAN, including device-tree matching, register-access setup, clocks, runtime PM, and several RAMINIT implementations.
- Important symbols: platform read/write helpers, `c_can_hw_raminit()` and `c_can_hw_raminit_syscon()` for different D_CAN RAM initialization schemes, driver-data tables (`c_can_drvdata`, `dra7_dcan_drvdata`, `am3352_dcan_drvdata`), OF/platform match tables, and suspend/resume handlers.
- Dependencies: platform resources, OF/property APIs, clock framework, runtime PM, `syscon/regmap` for out-of-band RAMINIT control on TI SoCs, and the shared C_CAN core.
- Integration role: this is the non-PCI frontend used on SoCs. It chooses between C_CAN and D_CAN register maps and configures optional syscon RAMINIT based on DT properties.
- Risks: RAMINIT handling is SoC-specific and synchronized with a global spinlock; wrong DT `syscon-raminit` arguments or instance IDs will break initialization. D_CAN-only suspend/resume paths are explicitly unsupported for plain C_CAN.
- Study notes: focus on the probe switch over `drvdata->id`; that is where the file decides register layout, 32-bit access mode, and RAMINIT strategy.
