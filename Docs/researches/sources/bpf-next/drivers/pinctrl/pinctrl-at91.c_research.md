# Research: sources/bpf-next/drivers/pinctrl/pinctrl-at91.c

Source group: `group-003016-5fe1a47c7177`
Grouped report: `Docs/researches/groups/group-003016-5fe1a47c7177_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-at91.c`
Purpose: older AT91 pinctrl/GPIO stack split across GPIO-bank platform devices plus a top-level pinctrl device that parses `atmel,pins` DT data into groups/functions and config bitfields.

Important symbols/configuration:
- Core data structures:
- `struct at91_gpio_chip` for each GPIO bank, including IRQ chaining and clocking.
- `struct at91_pinctrl` for global mux/function/group metadata.
- `struct at91_pmx_pin` encodes bank/pin/mux/config for one pin entry from DT.
- Internal config bitfield format (`PULL_UP`, `MULTI_DRIVE`, `DEGLITCH`, `PULL_DOWN`, `DIS_SCHMIT`, drive-strength bits, output bits, debounce bits, slew-rate bits) is stored directly in `grp->pins_conf[i].conf`.
- Multiple `at91_pinctrl_mux_ops` variants abstract SoC differences: rm9200, sam9x5, sam9x60, sama5d3.
- DT flow:
- GPIO bank devices probe first and populate global `gpio_chips[]`.
- Top-level pinctrl probe defers until all active bank devices exist.
- `at91_pinctrl_parse_functions()` / `parse_groups()` build function/group tables from the device tree.

Dependencies/integration:
- Strongly tied to DT shape: top-level pinctrl node contains function nodes; group nodes carry `atmel,pins = <bank pin mux config ...>`.
- Uses two platform drivers registered together at init: `gpio-at91` and `pinctrl-at91`.
- GPIO banks expose irqdomains and chained handlers; top-level pinctrl later adds gpio ranges and pin ranges.

Risks:
- Global state (`gpio_chips[]`, `gpio_banks`) couples multiple platform instances and probe ordering.
- `at91_dt_node_to_map()` stores config pointers directly to `grp->pins_conf[i].conf`, so maps reference mutable driver-owned memory rather than copied arrays.
- `at91_pinconf_set()` treats each config word as an aggregate internal bitfield, not Linux generic `PIN_CONFIG_*` packing, so this driver does not use `pinconf-generic`.
- Probe deferral depends on counting active GPIO-bank child nodes correctly; mismatches between DT and probed banks will stall pinctrl registration.

Study notes:
- This file represents the older AT91 pinctrl architecture, with much more driver-private config encoding than newer generic-pinconf-based drivers.
- The mux-op abstraction layer is the main portability mechanism across AT91/SAMA5/SAM9 generations.
