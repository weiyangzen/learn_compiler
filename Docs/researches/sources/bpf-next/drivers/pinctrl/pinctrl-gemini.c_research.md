# Research: sources/bpf-next/drivers/pinctrl/pinctrl-gemini.c

Source group: `group-003018-4fe8aea6aa0e`
Grouped report: `Docs/researches/groups/group-003018-4fe8aea6aa0e_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-gemini.c`
- Purpose: Cortina Gemini group-oriented pinctrl driver for two chip/package variants (`3512`, `3516`). It manages large fixed pin-group inventories, global pad-mux control bits, limited per-pin skew tuning, and group drive strength.
- Important symbols/config:
  - `struct gemini_pin_group` is the key abstraction: group name, member pins, `mask` bits to clear, `value` bits to set, and optional `driving_mask` in `GLOBAL_IODRIVE`.
  - `GLOBAL_MISC_CTRL` controls most muxing. The comment is critical: several bits are effectively one-way fuses in hardware semantics (`*_ENABLE` cannot be re-enabled once disabled; `*_DISABLE` cannot be disabled once enabled).
  - Variant-specific data dominates the file: full pin descriptor arrays (`gemini_3512_pins`, `gemini_3516_pins`), group pin lists, group definitions, and skew-config tables (`gemini_confs_*`).
  - `flash_pin` from `GLOBAL_STATUS_FLPIN` changes only the exposed pin list for `"pflashgrp"` by switching to `pflash_*_pins_extended`.
  - Pinconf support is narrow:
    - per-pin `PIN_CONFIG_SKEW_DELAY` for specific GMAC pins via `gemini_confs_*`
    - per-group `PIN_CONFIG_DRIVE_STRENGTH` for groups that define `driving_mask`
- Dependencies/integration:
  - Uses a parent syscon regmap (`syscon_node_to_regmap(parent->of_node)`), so the pinctrl node is a child of a broader system-control block.
  - Registers standard `pinctrl_ops`, `pinmux_ops`, and generic `pinconf_ops`; DT mapping is delegated to `pinconf_generic_dt_node_to_map_all`.
  - `gemini_pmx_probe()` identifies the chip by `GLOBAL_WORD_ID`, selects the correct static tables, logs initial mux state, reads the flash-pin strap, and registers the pinctrl device.
- Risks:
  - `gemini_pmx_set_mux()` logs hardware-limit failures when bits do not change as expected, but still returns success.
  - `pflashgrps` includes `"pflashextgrp"`, but no such group is defined in the visible group tables; the actual extension behavior is implemented by `gemini_get_group_pins()` special-casing `"pflashgrp"` when `flash_pin` is set.
  - Group conflicts are encoded manually in `mask`/`value`; correctness depends entirely on the static tables, with no deeper conflict resolution layer visible here.
  - One small table bug is visible: the `"dram"` function sets `.num_groups = ARRAY_SIZE(idegrps)` instead of `dramgrps`; it is harmless only because both arrays currently have length 1.
- Study notes:
  - This is not a per-pin mux driver. Most user-visible mux choices are really coarse group enable/disable recipes over `GLOBAL_MISC_CTRL`.
  - The large GPIO subgroup taxonomy (`gpio0agrp`, `gpio0bgrp`, etc.) documents overlap/conflict regions against fixed-function blocks.
  - Read the comments around flash/LPC/SSP/TVC carefully; they capture the board-level multiplexing constraints better than the code alone.
