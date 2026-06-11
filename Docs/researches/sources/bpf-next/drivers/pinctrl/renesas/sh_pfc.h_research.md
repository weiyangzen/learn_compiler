# Research: sources/bpf-next/drivers/pinctrl/renesas/sh_pfc.h

Source group: `group-003056-3f4be8516d00`
Grouped report: `Docs/researches/groups/group-003056-3f4be8516d00_research.md`

## `sources/bpf-next/drivers/pinctrl/renesas/sh_pfc.h`
- **Purpose:** Central ABI-style header for the `sh-pfc` family. It defines the metadata structures, helper macros, and SoC callback contracts used by `pinctrl.c` and SoC-specific pinmux description files.
- **Important symbols/configuration:** Core structs are `sh_pfc`, `sh_pfc_soc_info`, `sh_pfc_pin`, `sh_pfc_pin_group`, `sh_pfc_function`, and the various register-description structs (`pinmux_cfg_reg`, `pinmux_drive_reg`, `pinmux_bias_reg`, `pinmux_data_reg`). The macro layer (`PINMUX_CFG_REG*`, `PINMUX_DATA*`, `PORT_GP_*`, `PINMUX_GPIO_GP_ALL`, etc.) is the main DSL for describing SoC pin hardware.
- **Dependencies/integration:** Depends on generic pinconf constants and kernel helpers like `BUILD_BUG_ON_ZERO`, `GENMASK`, and compile-time array sizing. Numerous `extern` declarations expose SoC pinmux info objects defined elsewhere.
- **Integration role:** This header is the schema for the whole Renesas/SuperH pinctrl subsystem: SoC files instantiate these structs/macros; the generic core interprets them.
- **Risks:** The macro DSL is powerful but hard to audit. Many constructs rely on compile-time size tricks and enum-array alignment; mistakes can compile into very subtle register-description bugs. The header also encodes assumptions about GPIO numbering, GPSR/IPSR/MOD_SEL models, and bias register shapes.
- **Study notes:** Read this as a description language, not just declarations. The most valuable pieces are the `sh_pfc_soc_info` contract and the register-description macros, because they explain how SoC-specific pinmux tables are meant to be authored.
