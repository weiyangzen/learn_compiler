# Research: sources/bpf-next/drivers/pinctrl/pinctrl-pef2256.c

Source group: `group-003021-14b590216d8c`
Grouped report: `Docs/researches/groups/group-003021-14b590216d8c_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-pef2256.c`
- Purpose: compact pinmux driver for the PEF2256/FALC56 framer, exposing eight pins (`RP[A-D]`, `XP[A-D]`) whose function is selected through four port-configuration registers.
- Important symbols: versioned register field definitions (`PEF2256_12_*`, `PEF2256_2X_*`), `struct pef2256_pinreg_desc`, `struct pef2256_function_desc`, `pef2256_set_mux()`, and `pef2256_reset_pinmux()`.
- Configuration model: version 1.2 and version 2.x use different bit layouts and function sets. v2.x adds GPIO-like functions (`GPI`, `GPOH`, `GPOL`) and `LOS`; both versions share the same 1-group-per-pin pinctrl model.
- Dependencies/integration: integrates as a child of the framer device using `pef2256_get_regmap()` and `pef2256_get_version()` from `<linux/framer/pef2256.h>`. Probe also copies the parent firmware node onto the platform device with `device_set_node()`.
- Risks: probe unconditionally rewrites all PC1..PC4 registers in `pef2256_reset_pinmux()`, so any preexisting hardware pinmux state is discarded; there is no pinconf/gpio layer, only mux selection.
- Study notes: the notable design choice is the forced reset away from hardware defaults because the reset mux maps every receive/transmit pin to shared `SYPR/SYPX` signals, which the driver treats as unusable.
