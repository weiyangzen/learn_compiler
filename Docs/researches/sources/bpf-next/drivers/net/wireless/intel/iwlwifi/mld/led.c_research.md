# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/led.c

Source group: `group-002811-2a0d593c5cb4`
Grouped report: `Docs/researches/groups/group-002811-2a0d593c5cb4_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/led.c`
Optional LED support that maps Linux LED class state into firmware `LEDS_CMD`. `iwl_mld_leds_init()` validates module LED mode, registers a `led_classdev`, optionally wires the standard radio trigger, and `iwl_mld_led_config_fw()` reapplies brightness after firmware restarts; command submission is async through `iwl_mld_send_led_fw_cmd()`. Risks are small but state-sensitive: all operations assume `fw_status.running`, and init/exit must keep the dynamically allocated LED name in sync with classdev registration.
