# Research: sources/bpf-next/drivers/pinctrl/intel/Kconfig

Source group: `group-002999-144a89c5fab2`
Grouped report: `Docs/researches/groups/group-002999-144a89c5fab2_research.md`

## `sources/bpf-next/drivers/pinctrl/intel/Kconfig`
- Purpose: Kconfig menu for Intel pinctrl/GPIO drivers, defining both the common core symbol and platform-specific frontends.
- Important symbols/config: `PINCTRL_INTEL` is the hidden common dependency selecting `PINMUX`, `PINCONF`, `GENERIC_PINCONF`, `GPIOLIB`, and `GPIOLIB_IRQCHIP`; per-SoC options like `PINCTRL_ALDERLAKE`, `PINCTRL_CANNONLAKE`, `PINCTRL_BROXTON` select it.
- Dependencies/integration: menu depends on `(ACPI && X86) || COMPILE_TEST`; `source "drivers/pinctrl/intel/Kconfig.tng"` extends the family with Tangier-era parts not listed inline.
- Risks/study notes: some entries are `bool` while most are `tristate`, so link/load behavior varies by platform; help text embeds current platform coverage and is part of the user-facing ABI for config discoverability.
