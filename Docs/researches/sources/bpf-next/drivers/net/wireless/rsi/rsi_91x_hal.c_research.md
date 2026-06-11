# Research: sources/bpf-next/drivers/net/wireless/rsi/rsi_91x_hal.c

Source group: `group-002909-46c8a525ece0`
Grouped report: `Docs/researches/groups/group-002909-46c8a525ece0_research.md`

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_91x_hal.c`
- Purpose: RSI HAL/firmware-loader and descriptor-preparation layer, spanning packet framing, beacon generation, bootloader command flow, and firmware download for 9113/9116 devices.
- Important symbols: TX path helpers `rsi_prepare_mgmt_desc()`, `rsi_prepare_data_desc()`, `rsi_send_{mgmt,data,bt}_pkt()`, `rsi_prepare_beacon()`, bus wrapper `rsi_send_pkt_to_bus()`, and firmware-loader path `rsi_hal_device_init()` plus many `bl_*` helpers.
- Firmware/configuration: hardcoded firmware metadata tables select image names by `coex_mode`; 9113 uses flash/QSPI upgrade logic with ping/pong buffers and CRC checks, while 9116 loads TA firmware into RAM and optionally parses a bootloader chunk table.
- Dependencies: firmware API, Bluetooth headers, host-interface ops (`master_reg_read/write`, `load_data_master_write`, etc.), management/common state, SDIO-specific access conventions, and mac80211 frame helpers.
- Integration role: sits directly below the core queueing path, turns mac80211 packets into device-specific frame descriptors, and performs early device bring-up by loading firmware and advancing FSM state.
- Risks: many transport- and device-specific magic addresses/constants are baked in; headroom/alignment handling is manual in descriptor builders; bootloader flows use polling/timers and are sensitive to register protocol mismatches or bad firmware images.
- Study notes: this file mixes two concerns: runtime packet formatting and boot-time firmware loading. The firmware-loader portion is the most hardware-specific and easiest place for bring-up failures.
