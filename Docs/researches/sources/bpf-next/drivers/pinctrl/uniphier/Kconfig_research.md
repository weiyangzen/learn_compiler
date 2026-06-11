# Research: sources/bpf-next/drivers/pinctrl/uniphier/Kconfig

Source group: `group-003067-d6104c02186e`
Grouped report: `Docs/researches/groups/group-003067-d6104c02186e_research.md`

## `sources/bpf-next/drivers/pinctrl/uniphier/Kconfig`
- Purpose: Defines the UniPhier pinctrl driver menu and per-SoC build switches.
- Important symbols/configuration: top-level `menuconfig PINCTRL_UNIPHIER` with `depends on ARCH_UNIPHIER || COMPILE_TEST`, `OF && MFD_SYSCON`, `default ARCH_UNIPHIER`, `select PINMUX`, `select GENERIC_PINCONF`; subordinate boolean symbols for `LD4`, `PRO4`, `SLD8`, `PRO5`, `PXS2`, `LD6B`, `LD11`, `LD20`, `PXS3`, `NX1`.
- Dependencies: UniPhier pinctrl depends on device tree and a syscon-backed MFD interface; architecture defaults differ between older ARM and newer ARM64 variants.
- Integration role: Controls which SoC-specific UniPhier pinctrl translation units are built on top of the shared core.
- Risks: All child SoC options are simple `bool`s with architecture defaults but no explicit dependency on the parent beyond the `if PINCTRL_UNIPHIER` block; maintenance must keep SoC list synchronized with the Makefile and source files.
- Study notes: The menu cleanly separates the shared infrastructure symbol from per-SoC tables, unlike TI’s single-driver configuration.
