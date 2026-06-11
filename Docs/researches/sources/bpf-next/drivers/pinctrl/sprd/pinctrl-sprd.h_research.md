# Research: sources/bpf-next/drivers/pinctrl/sprd/pinctrl-sprd.h

Source group: `group-003060-a364e7933454`
Grouped report: `Docs/researches/groups/group-003060-a364e7933454_research.md`

## `sources/bpf-next/drivers/pinctrl/sprd/pinctrl-sprd.h`
- Small shared header defining the compact SoC pin-description format consumed by the SPRD core and emitted by SoC-specific table files.
- `SPRD_PIN_INFO()` packs pin number, type, bit offset, bit width, and register index into one integer. `SPRD_PINCTRL_PIN_DATA()` reverses that packing into `struct sprd_pins_info`.
- `enum pin_type` defines the three register models used by the core: `GLOBAL_CTRL_PIN`, `COMMON_PIN`, and `MISC_PIN`.
- Exported API is intentionally narrow: `sprd_pinctrl_core_probe()`, `sprd_pinctrl_remove()`, and `sprd_pinctrl_shutdown()`.
- Integration role: this header is the ABI between SoC tables such as `pinctrl-sprd-sc9860.c` and the shared implementation in `pinctrl-sprd.c`.
- Risks: bit allocations are fixed-width (`num` 12 bits, `type` 4, `offset` 8, `width` 4, `reg` 4). Larger future SoC encodings would need format changes, not just bigger constants.
- Study notes: the `reg` field is not always a byte offset; the core interprets it differently for global control versus common/misc pins.
