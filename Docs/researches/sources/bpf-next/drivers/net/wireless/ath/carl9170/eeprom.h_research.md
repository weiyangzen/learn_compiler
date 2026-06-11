# Research: sources/bpf-next/drivers/net/wireless/ath/carl9170/eeprom.h

Source group: `group-002765-ef76bcabe055`
Grouped report: `Docs/researches/groups/group-002765-ef76bcabe055_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/eeprom.h`
- Purpose: defines the on-device EEPROM layout and related calibration/LED metadata used by the driver.
- `struct ar9170_eeprom` is the main packed binary schema. It includes device identity, regulatory domains, MAC address, RX/TX chain masks, customer data, per-band modal headers, calibration pier tables, target powers, CTL edge data, and subsystem ID.
- Calibration substructures are central for PHY bring-up: `struct ar9170_eeprom_modal`, `struct ar9170_calibration_data_per_freq`, `struct ar9170_calibration_target_power_legacy`, `struct ar9170_calibration_target_power_ht`, and `struct ar9170_calctl_data`.
- Constants like `AR5416_MAX_CHAINS`, pier counts, target-power counts, and `AR5416_NUM_CTLS` encode the expected EEPROM geometry. All structs are `__packed`, signaling ABI sensitivity to firmware/EEPROM binary layout.
- LED mode bit definitions (`AR9170_LED_MODE_*`) and `struct ar9170_led_mode` describe EEPROM-configurable LED behavior, though the visible LED implementation in `led.c` only directly toggles GPIOs.
- Risks/study notes: endian correctness matters (`__le16`, `__le32` everywhere). Any parser bug here directly affects regulatory setup, PHY calibration, TX power, and MAC identity. This file is effectively a hardware ABI document.
