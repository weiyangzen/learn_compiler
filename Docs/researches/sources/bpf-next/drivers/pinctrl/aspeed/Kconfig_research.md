# Research: sources/bpf-next/drivers/pinctrl/aspeed/Kconfig

Source group: `group-002992-6449563e0c7f`
Grouped report: `Docs/researches/groups/group-002992-6449563e0c7f_research.md`

## `sources/bpf-next/drivers/pinctrl/aspeed/Kconfig`
Purpose: Kconfig menu definitions for Aspeed pinctrl support, separate from the Actions OWL drivers above.

Important symbols/configuration: `PINCTRL_ASPEED` is the hidden base symbol enabling shared objects and selecting `MFD_SYSCON`, `PINMUX`, `PINCONF`, `GENERIC_PINCONF`, and `REGMAP_MMIO`. `PINCTRL_ASPEED_G4`, `G5`, and `G6` are user-visible booleans gated by machine-specific symbols or `COMPILE_TEST`, all requiring `OF`.

Dependencies: architecture symbols `ARCH_ASPEED` / `MACH_ASPEED_G*`, device tree support, and the Linux pinctrl/regmap stack.

Integration role: controls whether the Aspeed pinctrl objects in the adjacent `Makefile` are built.

Risks: `PINCTRL_ASPEED` is `bool` without prompt, so it is only reachable through the SoC-specific options. GPIO support is explicitly separate, so enabling pinctrl alone does not provide GPIO.

Study notes: this file is straightforward build plumbing; the interesting detail is the layered symbol structure where SoC options select a common hidden base.
