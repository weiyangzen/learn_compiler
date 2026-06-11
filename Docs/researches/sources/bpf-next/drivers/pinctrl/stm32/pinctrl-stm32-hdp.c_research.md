# Research: sources/bpf-next/drivers/pinctrl/stm32/pinctrl-stm32-hdp.c

Source group: `group-003060-a364e7933454`
Grouped report: `Docs/researches/groups/group-003060-a364e7933454_research.md`

## `sources/bpf-next/drivers/pinctrl/stm32/pinctrl-stm32-hdp.c`
- Dedicated driver for STM32 Hardware Debug Port, not a general GPIO-bank pinctrl. It exposes 8 HDP pins, 16 selectable functions per pin, and a generic output-only gpiochip for driving `gpoval` mux selections.
- Hardware model:
  - `HDP_CTRL` enables/disables the block.
  - `HDP_MUX` selects one of 16 signals per HDP line.
  - `HDP_GPOSET/GPOCLR/GPOVAL` drive output values when a pin is muxed to `gpovalN`.
  - `HDP_VERR/IPIDR/SIDR` are identification/version registers.
- Function naming is SoC-specific. Three `func_name_*` tables supply 128 names each via OF match data for MP13, MP15, or MP25.
- Pinctrl integration is minimal:
  - 8 one-pin groups named `HDP0..HDP7`.
  - 128 logical functions (`HDP_PIN * HDP_FUNC`).
  - `stm32_hdp_pinmux_set_mux()` writes the 4-bit field for the selected pin in `HDP_MUX`.
  - DT mapping delegates to generic pinconf helpers.
- GPIO integration uses `gpio_generic_chip` with `GPIO_GENERIC_NO_INPUT`, fixed output direction, and names matching HDP pins; this is for `gpoval` driving, not general-purpose bidirectional GPIO.
- Power-management and security integration:
  - Optional firewall grants via `stm32_firewall_get_grant_all_access()`.
  - Suspend stores `HDP_GPOSET`, selects pinctrl sleep state, and disables the clock.
  - Resume re-enables clock, restores control/GPO/mux state, then selects default pinctrl state.
- Risks:
  - `func_selector %= HDP_FUNC` means the pinmux layer ignores the high-level function index’s pin component and trusts the group selection to target the correct pin.
  - `gposet_conf` restoration only covers set-state snapshot, not explicit clear/value history beyond what hardware reconstructs.
  - Function names include many `"none"` slots; userspace/DT must avoid selecting meaningless mux values.
- Study notes: unlike the main STM32 core, this driver has no per-bank IRQ or alternate-function register programming; it is a small muxed observation/output block.
