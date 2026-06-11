# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/leds.c

Source group: `group-002723-387febb9334c`
Grouped report: `Docs/researches/groups/group-002723-387febb9334c_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/leds.c`
Purpose: optional LED support layer that exposes a per-radio LED class device and drives the hardware GPIO through WMI commands.

Important symbols/configuration:
- `ath10k_leds_set_brightness_blocking()` updates `ar->leds.gpio_state_pin` and calls `ath10k_wmi_gpio_output()` when the device state is `ATH10K_STATE_ON`.
- `ath10k_leds_start()` reconfigures the LED GPIO on startup because firmware may reset it.
- `ath10k_leds_register()` creates the LED device named `ath10k-<wiphy>` with active-low semantics and `LEDS_GPIO_DEFSTATE_KEEP`.
- All behavior is gated by `ar->hw_params.led_pin != 0`.

Dependencies/integration:
- Depends on Linux LED core plus ath10k WMI GPIO helpers and `conf_mutex`.
- Integrates with board-specific `led_pin` configuration from hardware params and is meant to be called during start/register/unregister flows from core code.

Risks:
- No explicit error handling around WMI GPIO configure/output calls in this file.
- Brightness changes silently do nothing while firmware is not running.
- Active-low XOR logic must match board wiring; incorrect `led_pin` or polarity would invert behavior.

Study notes:
- This is a thin shim; the substantive hardware control lives in WMI GPIO operations and board capability selection.
