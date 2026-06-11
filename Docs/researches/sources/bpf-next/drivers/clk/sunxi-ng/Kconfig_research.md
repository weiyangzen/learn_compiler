# Research: sources/bpf-next/drivers/clk/sunxi-ng/Kconfig

Source group: `group-001186-079b6367ea0d`
Grouped report: `Docs/researches/groups/group-001186-079b6367ea0d_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/Kconfig`
Kconfig menu for Allwinner `sunxi-ng` clock controller support. `SUNXI_CCU` is the top-level tristate, selects `RESET_CONTROLLER`, defaults on `ARCH_SUNXI`, and gates a long list of SoC-specific CCU/PRCM drivers with architecture or `COMPILE_TEST` dependencies.

Important configuration symbols are the per-SoC entries such as `SUN20I_D1_CCU`, `SUN20I_D1_R_CCU`, `SUN50I_A100_CCU`, `SUN50I_A100_R_CCU`, `SUN4I_A10_CCU`, and the special `SUN5I_CCU` boolean that requires `SUNXI_CCU=y`. Integration role is build-time feature selection and module composition; it directly drives the `Makefile` object list. Risk points are dependency asymmetry and symbol type differences (`bool` vs `tristate`), which can change link behavior and modularity. Study note: PRCM/R variants are split into separate drivers rather than hidden inside the main SoC symbols.
