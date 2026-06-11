# Research: sources/bpf-next/drivers/pinctrl/pinctrl-amd.h

Source group: `group-003016-5fe1a47c7177`
Grouped report: `Docs/researches/groups/group-003016-5fe1a47c7177_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-amd.h`
Purpose: AMD driver-private hardware description header containing register fields, pin/group/function tables, and the central `struct amd_gpio`.

Important symbols/configuration:
- Register offsets and bit definitions such as `WAKE_INT_MASTER_REG`, `INTERRUPT_*`, `PULL_*`, `OUTPUT_*`, `DRV_STRENGTH_*`, debounce fields, and wake-source masks.
- `struct amd_function` describes one IOMUX selector with up to `NSELECTS` groups.
- `struct amd_gpio` is the runtime state shared across GPIO, pinctrl, IRQ, and PM paths.
- Large static topology tables:
- `kerncz_pins[]` lists exported pins.
- `kerncz_groups[]` enumerates per-pin function groups plus fixed groups like `i2c0`, `uart0`.
- `pmx_functions[]` maps each muxable GPIO index to its four `"IMX_Fx_GPIOy"` groups.

Dependencies/integration:
- Included only by `pinctrl-amd.c`; the tables are the driver’s hardware ABI knowledge.
- Uses kernel pinctrl macros like `PINCTRL_PIN()` and `PINCTRL_PINGROUP()` to build descriptors.

Risks:
- The topology is fully static and verbose; mismatches between tables and hardware are hard to audit.
- `PINGROUP` uses `(int[]){ ... }` for `funcs` in other drivers, but here the AMD tables avoid function lists entirely; group/function consistency depends on the macros expanding exactly as intended.
- Pins are non-contiguous in places (for example no `GPIO_63` entry is visible), so consumers must rely on descriptor tables rather than numeric assumptions.

Study notes:
- This file is effectively the AMD pin database.
- The `"IMX_F0_GPIOx"`..`"IMX_F3_GPIOx"` naming convention is what `amd_set_mux()` matches against when programming the IOMUX byte registers.
