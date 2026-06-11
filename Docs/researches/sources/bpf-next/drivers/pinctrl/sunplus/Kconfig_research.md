# Research: sources/bpf-next/drivers/pinctrl/sunplus/Kconfig

Source group: `group-003062-5d27416af0b3`
Grouped report: `Docs/researches/groups/group-003062-5d27416af0b3_research.md`

## `sources/bpf-next/drivers/pinctrl/sunplus/Kconfig`
- Purpose: Kconfig entry for the Sunplus SP7021 pinctrl/GPIO driver.
- Important configuration: `config PINCTRL_SPPCTL` is `tristate`, depends on `SOC_SP7021`, `OF`, and `HAS_IOMEM`, and selects the generic pinctrl/pinmux/pinconf helpers plus `GPIOLIB`.
- Dependencies: build is SoC-gated rather than generic vendor-gated, so this driver is intended only for SP7021-class systems.
- Integration role: exposes the driver to the kernel build and documents that one driver provides both pinctrl and GPIO functionality; the help text says the built module name is `sppinctrl`.
- Risks: because it force-selects several framework helpers, enablement assumes the driver fully conforms to those subsystem expectations.
- Study notes: the help text is the user-facing hint that GPIO is not a separate driver here.
