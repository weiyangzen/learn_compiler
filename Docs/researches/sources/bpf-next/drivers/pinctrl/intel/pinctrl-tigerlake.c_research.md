# Research: sources/bpf-next/drivers/pinctrl/intel/pinctrl-tigerlake.c

Source group: `group-003001-ebe4b3ac3547`
Grouped report: `Docs/researches/groups/group-003001-ebe4b3ac3547_research.md`

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-tigerlake.c`
- Purpose: Intel Tiger Lake PCH pinctrl/GPIO description tables for LP and H variants, with ACPI-based registration into the Intel common pinctrl driver.
- Important symbols: `TGL_*` register-layout macros, `tgllp_pins`/`tglh_pins`, community padgroups, `tgllp_soc_data`/`tglh_soc_data`, ACPI HIDs `INT34C5`, `INT34C6`, `INTC1055`.
- Dependencies/integration: depends on `pinctrl-intel.h`, ACPI matching, and `intel_pinctrl_probe_by_hid`; registered via `module_platform_driver`.
- Risks/study notes: this file is almost entirely topology data, so correctness depends on table accuracy; some padgroups intentionally use `INTEL_GPIO_BASE_NOMAP` for non-GPIO regions like HVCMOS/JTAG/SPI/vGPIO.
