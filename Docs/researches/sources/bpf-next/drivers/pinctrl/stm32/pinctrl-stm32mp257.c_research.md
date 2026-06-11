# Research: sources/bpf-next/drivers/pinctrl/stm32/pinctrl-stm32mp257.c

Source group: `group-003062-5d27416af0b3`
Grouped report: `Docs/researches/groups/group-003062-5d27416af0b3_research.md`

## `sources/bpf-next/drivers/pinctrl/stm32/pinctrl-stm32mp257.c`
- Purpose: STM32MP257 pinctrl description for a newer SoC generation, again split between a main controller and a Z-bank controller.
- Important symbols: `stm32mp257_pins[]` and `stm32mp257_z_pins[]` use `STM32_PIN_PKG(...)` with package bits `STM32MP_PKG_AI|AK|AL`; both match-data structs enable `.io_sync_control`, `.secure_control`, and `.rif_control`; `MODULE_DEVICE_TABLE(of, stm32mp257_pctrl_match)` exposes DT modaliases for module autoloading.
- Dependencies: uses the same shared STM32 pinctrl core, plus `<linux/module.h>` because this variant is registered with `module_platform_driver()` rather than `arch_initcall()`.
- Integration role: provides the mux catalog for newer peripherals visible in the strings here, including I3C, MDF/ADF, OCTOSPIM, PCIe sideband, and DCMIPP/PSSI combinations. The common probe path remains `stm32_pctl_probe`.
- Risks: the extra control flags imply tighter coupling to common-core support for synchronization, security, and RIF handling; package-specific entries and AI-only pins increase the chance of board/package mismatch.
- Study notes: this is the only STM32 file in the group built as a loadable module, with explicit `MODULE_AUTHOR`, `MODULE_DESCRIPTION`, and `MODULE_LICENSE`.
