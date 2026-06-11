# Research: sources/bpf-next/drivers/pinctrl/sprd/pinctrl-sprd-sc9860.c

Source group: `group-003060-a364e7933454`
Grouped report: `Docs/researches/groups/group-003060-a364e7933454_research.md`

## `sources/bpf-next/drivers/pinctrl/sprd/pinctrl-sprd-sc9860.c`
- SoC-specific descriptor file for the Spreadtrum SC9860 pin controller. It does not implement register logic itself; it enumerates all pins/control fields and hands them to the shared SPRD core via `sprd_pinctrl_core_probe()`.
- The large `enum sprd_sc9860_pins` encodes three pin classes with `SPRD_PIN_INFO()`: `GLOBAL_CTRL_PIN` bitfields in shared global registers, `COMMON_PIN` per-pad registers, and `MISC_PIN` companion misc registers. The early entries are mux/control selectors; the bulk are named pads and their `_MISC` twins.
- `sprd_sc9860_pins_info[]` expands each encoded constant with `SPRD_PINCTRL_PIN()`, producing the manifest the core consumes to compute register addresses and pin descriptions.
- Integration is minimal: `sprd_pinctrl_probe()` calls the common probe with the SC9860 table, OF match is `"sprd,sc9860-pinctrl"`, and remove/shutdown reuse shared exported helpers.
- Risks: ordering is ABI-like for the shared core, because `sprd_pinctrl_add_pins()` derives `COMMON_PIN` and `MISC_PIN` register offsets from array position and counts of prior pin types. Any table reordering or omission can silently remap registers. The visible gaps in pin numbers and reserved names also suggest the numbering is hardware-defined and should not be “cleaned up”.
- Study notes: this file is mostly data; pair it with `pinctrl-sprd.c` to understand how `reg`, `bit_offset`, and `bit_width` are interpreted for each pin type.
