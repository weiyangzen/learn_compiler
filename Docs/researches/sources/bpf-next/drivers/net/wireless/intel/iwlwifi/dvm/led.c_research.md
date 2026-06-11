# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/led.c

Source group: `group-002802-4dde6172ced6`
Grouped report: `Docs/researches/groups/group-002802-4dde6172ced6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/led.c`

Purpose: LED control integration for link/activity indication, including firmware LED commands and mac80211 throughput-triggered blinking.

Important symbols/configuration:
- `iwl_blink[]`: throughput-to-blink-period table used by mac80211 TPT trigger.
- `iwlagn_led_enable()`: enables LED register in hardware.
- `iwl_blink_compensation()`: adjusts blink timing using per-device `led_compensation`.
- `iwl_send_led_cmd()` and `iwl_led_cmd()`: build/send `REPLY_LEDS_CMD` and cache last on/off state in `priv->blink_on/off`.
- LED classdev callbacks: `iwl_led_brightness_set`, `iwl_led_blink_set`.
- Lifecycle: `iwl_leds_init()`, `iwl_leds_exit()`.

Dependencies:
- Linux LED subsystem (`led_classdev_register`), mac80211 LED trigger helpers, module params (`iwlwifi_mod_params.led_mode`), and firmware command transport via `iwl_dvm_send_cmd`.

Integration role:
- `mac80211.c` calls `iwl_leds_init()` during HW registration and `iwlagn_led_enable()` on device start.
- LED mode may be default/blink/rf-state based on module param or device config.

Risks:
- LED updates are dropped if firmware is not `STATUS_READY`; user-visible LED state can lag actual link state during transitions.
- Allocation of `priv->led.name` must be paired with unregister/free; current lifecycle does that, but failures after registration need exact handling.
- Compensation math shifts by 6 and assumes a nonzero compensation factor from HW config.

Study notes:
- Control path is split: Linux LED API callbacks enter driver, then driver translates into firmware LED command semantics.
- The throughput blink trigger is mostly mac80211-driven; the driver mainly supplies the table and firmware command bridge.
