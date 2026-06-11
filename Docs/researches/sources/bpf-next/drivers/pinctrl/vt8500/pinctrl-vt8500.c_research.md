# Research: sources/bpf-next/drivers/pinctrl/vt8500/pinctrl-vt8500.c

Source group: `group-003069-859d64f5c301`
Grouped report: `Docs/researches/groups/group-003069-859d64f5c301_research.md`

## `sources/bpf-next/drivers/pinctrl/vt8500/pinctrl-vt8500.c`
Purpose: VT8500 SoC pinctrl frontend. It provides bank register layout, pin numbering, pin names, a parallel group-name list, and probe/DT registration.

Important symbols/configuration: `vt8500_banks[]` defines seven GPIO banks using `WMT_PINCTRL_BANK`; comments warn bank order controls exported pin numbering. `WMT_PIN(...)` macros encode bank/bit into pin IDs. `vt8500_pins[]` gives human-readable pin descriptors for UART/SPI/SD/MMC/MS/I2C/MII/IDE/video/LCD and external GPIO pins. `vt8500_groups[]` is a flat string array that must match `vt8500_pins[]` order exactly. `vt8500_pinctrl_probe()` packages these arrays into `struct wmt_pinctrl_data` and calls `wmt_pinctrl_probe()`.

Dependencies/integration: Depends on unseen `pinctrl-wmt.h` and `wmt_pinctrl_probe()`. Bound through `via,vt8500-pinctrl` and `builtin_platform_driver`.

Risks/study notes: This is purely data plumbing; the key maintenance hazard is ordering drift between macro-defined pin IDs, `vt8500_pins[]`, and `vt8500_groups[]`. Since group names are one-per-pin, the shared WMT core likely treats each pin as an individual selectable group.
