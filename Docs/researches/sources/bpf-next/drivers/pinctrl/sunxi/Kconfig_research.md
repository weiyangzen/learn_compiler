# Research: sources/bpf-next/drivers/pinctrl/sunxi/Kconfig

Source group: `group-003063-dba0b2cd99e5`
Grouped report: `Docs/researches/groups/group-003063-dba0b2cd99e5_research.md`

## `sources/bpf-next/drivers/pinctrl/sunxi/Kconfig`
Kconfig menu for Allwinner `sunxi` pinctrl drivers under `ARCH_SUNXI`.

Important symbols/configuration: hidden umbrella `PINCTRL_SUNXI` selects `PINMUX`, `GENERIC_PINCONF`, and `GPIOLIB`; each SoC/R-PIO option (`PINCTRL_SUN20I_D1`, `PINCTRL_SUN50I_A64_R`, etc.) selects the umbrella and often defaults on when matching machine/arch symbols are enabled.

Dependencies/integration: tied to platform config symbols like `MACH_SUN8I`, `ARM64 && ARCH_SUNXI`, or `RISCV && ARCH_SUNXI`; drives which objects the Makefile builds.

Risks: many entries are `default y` under matching arches, so support is often implicit rather than consciously selected; adding a new SoC requires keeping this file in sync with Makefile/object names.

Study notes: naming consistently distinguishes main PIO vs low-power/special `R` PIO blocks; the hidden core symbol centralizes subsystem dependencies.
