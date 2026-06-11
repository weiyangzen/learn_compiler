# Research: sources/bpf-next/include/dt-bindings/pinctrl/k210-fpioa.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/k210-fpioa.h`
Purpose: full function table and helper macros for Kendryte K210 FPIOA pinmuxing. Important symbols: `K210_PCF_*` enumerating 256 possible functions, `K210_FPIOA(pin, func)` packing pin/function, and power-domain selectors `K210_PC_POWER_*`. Dependencies/integration: used by K210 DTS pinmux descriptions. Risks/study notes: the header depends on `GENMASK(7, 0)` for `K210_PCF_MASK` without including a definition locally, so inclusion context matters; the table is effectively ABI data derived from the vendor SDK.
