# Research: sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier.h

Source group: `group-003069-859d64f5c301`
Grouped report: `Docs/researches/groups/group-003069-859d64f5c301_research.md`

## `sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier.h`
Purpose: Shared UniPhier pinctrl ABI for SoC description files. It defines the packed pin-attribute encoding, group/function descriptor types, helper macros, and core probe/PM declarations.

Important symbols/configuration: Bitfield layout macros split packed `drv_data` into input-enable, drive-control register index, drive type, pull-control register index, and pull direction. Enums `uniphier_pin_drv_type` and `uniphier_pin_pull_dir` define hardware policy values. Accessors like `uniphier_pin_get_drv_type()` unpack `drv_data`. Macros `UNIPHIER_PINCTRL_PIN`, `UNIPHIER_PINCTRL_GROUP`, `UNIPHIER_PINCTRL_GROUP_GPIO`, and `UNIPHIER_PINMUX_FUNCTION` generate descriptor initializers with a compile-time size check. Capability flags are `UNIPHIER_PINCTRL_CAPS_DBGMUX_SEPARATE` and `UNIPHIER_PINCTRL_CAPS_PERPIN_IECTRL`.

Dependencies/integration: Used by all UniPhier SoC data files and by the unseen generic UniPhier driver implementation. Depends on Linux pinctrl types and generic kernel bit helpers.

Risks/study notes: The packed attribute scheme stores an integer bitfield in `void *drv_data`; this is common in kernel pinctrl code but requires consistent word size assumptions and careful masking. `BUILD_BUG_ON_ZERO` in `UNIPHIER_PINCTRL_GROUP` catches pin/mux array length drift at compile time, which is critical for these table-heavy drivers.
