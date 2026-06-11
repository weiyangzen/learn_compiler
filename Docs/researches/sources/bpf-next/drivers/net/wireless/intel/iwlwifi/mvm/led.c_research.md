# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/led.c

Source group: `group-002815-098ca1a23aa8`
Grouped report: `Docs/researches/groups/group-002815-098ca1a23aa8_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/led.c`
- Purpose: small LED control layer exposing an `led_classdev` and mapping brightness changes either to a firmware LED command or direct CSR register writes.
- Important symbols:
  - `iwl_mvm_leds_init()` allocates/registers the LED class device and interprets module parameter `iwlwifi_mod_params.led_mode`.
  - `iwl_mvm_leds_sync()` reapplies LED state after firmware restart for newer device families.
  - `iwl_mvm_leds_exit()` unregisters and frees the LED name.
  - Internal dispatch: `iwl_mvm_led_set()` chooses firmware command vs CSR register; `iwl_mvm_send_led_fw_cmd()` sends `LEDS_CMD` asynchronously.
- Configuration: supported modes are effectively `RF_STATE` or disabled; `IWL_LED_BLINK` is explicitly rejected and downgraded. Firmware capability `IWL_UCODE_TLV_CAPA_LED_CMD_SUPPORT` selects command-based control.
- Dependencies: Linux LED subsystem, firmware-running state, transport register I/O, and mac80211 `wiphy_name()`/radio LED trigger naming.
- Integration role: called during MVM initialization and restart sync; keeps user-visible LED semantics aligned with RF state.
- Risks:
  - Async FW LED command failures are only warned, so LED desync is non-fatal and easy to miss.
  - Older families bypass firmware and write the CSR directly, so behavior differs significantly across hardware generations.
- Study notes: simple file; the most relevant interaction is `iwl_mvm_leds_sync()` being called from firmware bring-up in `fw.c`.
