## `sources/bpf-next/drivers/net/wireless/ath/carl9170/debug.c`
- Purpose: implements the CARL9170 `debugfs` surface. It exposes runtime state, queue contents, firmware/hardware counters, power-save state, VIF inventory, raw register access, and reset/reinit controls to developers.
- Core plumbing is `struct carl9170_debugfs_fops`, which binds per-file read/write callbacks, permissions, optional read buffer sizing, and a required device state. `carl9170_debugfs_read()` and `carl9170_debugfs_write()` enforce `ar->mutex` locking and `CHK_DEV_STATE(...)` gating before touching device state.
- Heavy macro use generates many files cheaply: `DEBUGFS_DECLARE_*`, `DEBUGFS_READONLY_FILE`, `DEBUGFS_HW_TALLY_FILE`, `DEBUGFS_HW_REG_FILE`, `DEBUGFS_QUEUE_DUMP`. This keeps the file declarative but makes control flow harder to inspect.
- Dependencies: kernel debugfs helpers, skb queue APIs, RCU list walking, register helpers such as `carl9170_read_reg`, `carl9170_write_reg`, `carl9170_read_mreg`, PHY helpers like `carl9170_get_noisefloor`, and restart/channel-reset paths.
- Integration role: `carl9170_debugfs_register()` creates files under the driver’s `wiphy->debugfsdir`; `carl9170_debugfs_unregister()` removes the subtree. The exposed files mirror state maintained in `main.c`, `mac.c`, `phy.c`, and firmware/debug statistics from `debug.h`.
- Risks: raw `hw_iowrite32` and `hw_ioread32` allow direct register manipulation; `bug` can force resets and reinit paths. Read handlers often format large transient buffers with fixed-size allocations; truncation is silent. `hw_ioread32` mutates the ring without taking `ring_lock`, even though `debug.h` declares one.

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/debug.h`
- Purpose: shared debug/statistics definitions backing `debug.c`.
- `struct hw_stat_reg_entry` pairs register addresses with printable names. Static arrays like `hw_rx_tally_regs`, `hw_phy_errors_regs`, `hw_tx_tally_regs`, `hw_wlan_queue_regs`, `hw_ampdu_info_regs`, and `hw_pta_queue_regs` define the hardware counters and register groups that debugfs reads.
- `struct ath_stats` stores cumulative and per-sample values. `DEFINE_TALLY` creates both `*_sum` and `*_counter` arrays; `DEFINE_STAT` creates snapshot-only arrays.
- `struct carl9170_debug` carries `stats`, a fixed-size register readback ring (`CARL9170_DEBUG_RING_SIZE` = 64), head/tail indices, a `ring_lock`, and a delayed work item.
- Dependencies: register names from `hw.h`, firmware descriptor/command types from `fwdesc.h` and `fwcmd.h`, and regulatory types from `../regd.h`.
- Study note: this header is the contract between debugfs formatting code and the driver’s per-device debug state. It also reveals which hardware MIB-style counters the driver considers worth tracking.

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/eeprom.h`
- Purpose: defines the on-device EEPROM layout and related calibration/LED metadata used by the driver.
- `struct ar9170_eeprom` is the main packed binary schema. It includes device identity, regulatory domains, MAC address, RX/TX chain masks, customer data, per-band modal headers, calibration pier tables, target powers, CTL edge data, and subsystem ID.
- Calibration substructures are central for PHY bring-up: `struct ar9170_eeprom_modal`, `struct ar9170_calibration_data_per_freq`, `struct ar9170_calibration_target_power_legacy`, `struct ar9170_calibration_target_power_ht`, and `struct ar9170_calctl_data`.
- Constants like `AR5416_MAX_CHAINS`, pier counts, target-power counts, and `AR5416_NUM_CTLS` encode the expected EEPROM geometry. All structs are `__packed`, signaling ABI sensitivity to firmware/EEPROM binary layout.
- LED mode bit definitions (`AR9170_LED_MODE_*`) and `struct ar9170_led_mode` describe EEPROM-configurable LED behavior, though the visible LED implementation in `led.c` only directly toggles GPIOs.
- Risks/study notes: endian correctness matters (`__le16`, `__le32` everywhere). Any parser bug here directly affects regulatory setup, PHY calibration, TX power, and MAC identity. This file is effectively a hardware ABI document.

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/fw.c`
- Purpose: parses and validates firmware images, extracts descriptor data, verifies checksums, and projects firmware capabilities into driver/mac80211 configuration.
- Descriptor walking centers on `carl9170_fw_find_desc()`, `carl9170_fw_verify_descs()`, and `carl9170_find_fw_desc()`. The logic treats the firmware as a descriptor-bearing blob starting at the `OTUS_MAGIC` descriptor and ending at `LAST_MAGIC`.
- `carl9170_fw_checksum()` validates both firmware payload CRC and descriptor-header CRC when a `CHK` descriptor is present. `valid_dma_addr()` and `valid_cpu_addr()` fence firmware-supplied addresses against SRAM/PRAM ranges from `hw.h`.
- `carl9170_fw()` is the main capability loader. It checks mandatory features (`COMMAND_PHY`, `HANDLE_BACK_REQ`, `USB_INIT_FIRMWARE`), sets booleans like `tx_stream`, `rx_stream`, `rx_filter`, `hw_counters`, `ba_filter`, `disable_offload_fw`, and publishes interface combinations and `wiphy` flags/modes.
- Integration role: `carl9170_parse_firmware()` is a pre-registration step used before `main.c` allocates runtime structures sized by firmware data, such as `fw.vif_num`, `fw.mem_blocks`, TX headroom, and supported interface types.
- Risks: firmware descriptors are trusted only after shape/range checks, but many later driver allocations and limits derive from them. A malformed but checksum-valid image could still stress assumptions; the code explicitly treats implausible values as “malicious tampering.”

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/fwcmd.h`
- Purpose: shared command/response ABI between host driver and CARL9170 firmware.
- `enum carl9170_cmd_oids` enumerates control-plane operations: register reads/writes, reset/reboot, beacon control, TSF read, RX filter, WoL, tally, key management, frequency/RF init, and power-save. It also defines async variants and firmware response/trap IDs.
- Packed command payload structs define exact wire formats: `carl9170_set_key_cmd`, `carl9170_disable_key_cmd`, `carl9170_rf_init`, `carl9170_psm`, `carl9170_rx_filter_cmd`, `carl9170_bcn_ctrl_cmd`, `carl9170_wol_cmd`, plus flexible register list layouts.
- `struct carl9170_cmd_head`, `struct carl9170_cmd`, and `struct carl9170_rsp` are the top-level transport frames. `CARL9170_MAX_CMD_LEN` = 64 and payload length = 60 are key transport constraints reused throughout the driver.
- TX completion ABI is intentionally duplicated: firmware-side `struct carl9170_tx_status` and host-side `_carl9170_tx_status` must stay bit-compatible. The comment explicitly warns about compiler/layout fragility.
- Integration role: `mac.c`, `phy.c`, and `main.c` build these payloads and pass them to helpers like `carl9170_exec_cmd()`. `fwdesc.h` feature bits advertise which command families are supported.
- Risks/study notes: this header is binary-interface critical. Changes to packing, field widths, or enum values would break firmware compatibility. The RX filter semantics are inverted: set bits mean “discard/filter,” which is easy to misuse.

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/fwdesc.h`
- Purpose: defines the firmware descriptor format embedded in firmware images and the feature-bit vocabulary interpreted by `fw.c`.
- `enum carl9170fw_feature_list` lists capability bits such as miniboot, USB stream modes, PHY/CAM commands, CAB queuing, PSM, RX filter, WoL, HW counters, BA filter, and byte-write support.
- Descriptor types are identified by 4-byte magics (`OTAR`, `MOTD`, `CHK`, `TXSQ`, `LAST`, etc.). Each descriptor begins with `struct carl9170fw_desc_head`, followed by a type-specific packed body such as `carl9170fw_otus_desc`, `carl9170fw_motd_desc`, `carl9170fw_chk_desc`, or `carl9170fw_txsq_desc`.
- Helper macros/inlines are important integration points: `carl9170fw_for_each_hdr`, `CHECK_HDR_VERSION`, `carl9170fw_supports()`, `carl9170fw_desc_cmp()`, and `carl9170fw_size_check()`. `fw.c` relies on these for safe scanning and compatibility checks.
- The date encoding helpers (`CARL9170FW_SET_*` / `GET_*`) and `MOTD` descriptor support version reporting to userspace via kernel logs and `wiphy->fw_version`.
- Risks: `CARL9170FW_LAST_DESC_SIZE` is defined as `sizeof(struct carl9170fw_fix_desc)` rather than `sizeof(struct carl9170fw_last_desc)`. `fw.c` uses that constant during verification; it may be intentional minimum-size reuse, but it is a point worth auditing.

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/hw.h`
- Purpose: master register map and low-level hardware constants for the AR9170/CARL9170 device.
- It defines base addresses and bitfields across many blocks: UART, timer, MAC, random number generator, GPIO, memory controller/SPI/EEPROM, interrupt controller, power/reset, USB controller, and PTA bridge. The MAC section is especially dense and feeds `mac.c`, `debug.h`, and `debug.c`.
- Memory-space constants (`AR9170_SRAM_OFFSET/SIZE`, `AR9170_PRAM_OFFSET/SIZE`) are security-relevant; `fw.c` uses them to validate firmware-supplied addresses.
- It also defines transport and capability constants: endpoint enums, TX queue enums, stream framing (`struct ar9170_stream`), beacon timing constant `CARL9170_PRETBTT_KUS`, ACK table sizing, and helper bitfield macros `SET_VAL`, `GET_VAL`, etc.
- Integration role: nearly every source file in this subset depends on this header, either for programming registers, validating addresses, or understanding queue/endpoint topology.
- Study notes: treat this as the hardware contract. The undocumented “magic” register values written in `mac.c` and `phy.c` only make sense relative to these field definitions.

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/led.c`
- Purpose: GPIO-backed LED control, with optional registration into the Linux LED subsystem.
- Baseline functions are always available: `carl9170_led_set_state()` writes GPIO data, and `carl9170_led_init()` configures GPIO 0/1 as outputs and turns LEDs off.
- Under `CONFIG_CARL9170_LEDS`, delayed-work driven blink aggregation is enabled. `carl9170_led_update()` coalesces state changes across up to `AR9170_NUM_LEDS`, computes a blink delay from toggle frequency, writes GPIO state, and requeues itself if activity continues.
- `carl9170_led_set_brightness()` is the LED class callback. It does not write hardware immediately; it records toggles and schedules deferred work, which reduces register churn and collapses bursts.
- `carl9170_led_register()` registers LED class devices named `carl9170-<wiphy>::tx` and optionally `::assoc`, with triggers from mac80211. `carl9170_led_unregister()` tears them down safely.
- Risks/study notes: LED writes are suppressed when the device is not accepting commands. Behavior also depends on the runtime `CARL9170_ONE_LED` feature flag, but the source for that flag is not visible here.

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/mac.c`
- Purpose: programs MAC-layer registers and firmware key-management commands for rate control, QoS/EDCF, addressing, operating mode, beacon timing, retries, and per-channel transmit power.
- Initialization/config helpers include `carl9170_init_mac()`, `carl9170_set_qos()`, `carl9170_set_slot_time()`, `carl9170_set_mac_rates()`, `carl9170_set_rts_cts_rate()`, and `carl9170_set_dyn_sifs_ack()`. Most batch writes use `carl9170_regwrite_begin()/finish()` to minimize command traffic.
- Addressing and mode setup center on `carl9170_set_mac_reg()`, `carl9170_mod_virtual_mac()`, `carl9170_update_multicast()`, and `carl9170_set_operating_mode()`. The driver models one “main” VIF that determines CAM/MAC mode, with additional VIFs represented via ACK-table slots.
- Beacon timing is handled by `carl9170_set_beacon_timers()`, which derives `global_beacon_int` and `global_pretbtt` from the active VIF topology and role. It enforces a lower bound and encodes DTIM / AP / IBSS / STA-PS bits into MAC registers.
- Security integration: `carl9170_upload_key()` and `carl9170_disable_key()` package `fwcmd.h` key commands; `carl9170_set_mac_tpc()` uses EEPROM-derived power tables populated by `phy.c`.
- Risks: several hard-coded magic values lack local explanation. Mode logic is role-sensitive and easy to regress, especially around monitor/sniffer behavior and software decryption fallbacks.

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/main.c`
- Purpose: main mac80211 integration layer and driver lifecycle manager. It wires the device into `ieee80211_ops`, owns queue/VIF/AMPDU state transitions, handles restart logic, registration, EEPROM parsing, and optional subsystems like LEDs/WPS/HWRNG/debugfs.
- Module parameters matter globally: `nohwcrypt` disables HW crypto offload; `noht` disables aggregation/HT features. Static rate tables, channel tables, and HT capability templates define what gets exposed once EEPROM/firmware permit it.
- Runtime control is concentrated in mac80211 ops: `start/stop`, interface add/remove, config/filter updates, key management, survey/stat collection, station lifecycle, AMPDU actions, and flush semantics. `carl9170_restart()` plus `carl9170_restart_work()` provide recovery from firmware/PHY/USB failures.
- VIF handling is a key architectural constraint: only one main interface drives hardware operating mode; others become “slave” ACK-table entries. `carl9170_op_add_interface()` / `remove_interface()` maintain `vif_bitmap`, `vif_list`, per-VIF beacon state, and sequence-table reset.
- Registration path: `carl9170_alloc()` creates `ieee80211_hw`, initializes queues/work items/locks, and sets feature flags. `carl9170_register()` reads/parses EEPROM, initializes regulatory state, registers with mac80211, then hooks debugfs/LED/WPS/HWRNG conditionally.
- Risks/study notes: this file is concurrency-heavy, combining mutexes, spinlocks, RCU, atomics, completions, and delayed work. It also mutates static band capability structs during EEPROM parsing, which is subtle global state if multiple devices ever coexist.

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/phy.c`
- Purpose: PHY/RF initialization, channel switching, calibration-data application, TX power derivation, and noise-floor collection.
- The file contains major hardware bring-up tables: `ar5416_phy_init[]`, `carl9170_rf_initval[]`, and `carl9170_phy_freq_params[]`. These encode register presets and per-channel delta-slope coefficients for HT/non-HT channel programming.
- `carl9170_init_phy()`, `carl9170_init_phy_from_eeprom()`, `carl9170_init_rf_banks_0_7()`, and `carl9170_init_rf_bank4_pwr()` translate EEPROM modal data plus channel/bandwidth into concrete PHY/RF register writes.
- Calibration and power logic is substantial. `carl9170_set_freq_cal_data()` interpolates VPD/power pier data; `carl9170_set_power_cal()` interpolates target powers; `carl9170_calc_ctl()` applies regulatory/CTL edge caps and computes `heavy_clip`.
- `carl9170_set_channel()` is the integration hotspot. It resets BB/ADDA, programs PHY/RF tables, triggers `CARL9170_CMD_FREQ_START` and `CARL9170_CMD_RF_INIT`, writes turbo/HT state, loads calibration/power data, sets MAC TPC, and retries/restarts on PHY init failure.
- Risks: this is table-driven low-level code with many magic constants and tight coupling to EEPROM contents. Recursive retry inside `carl9170_set_channel()` is bounded indirectly by `chan_fail`; repeated failures escalate to full device restart.

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/phy.h`
- Purpose: PHY register map and bitfield definitions used by `phy.c` and some debug/noise logic.
- It defines the PHY base region and hundreds of field masks for turbo mode, timing, AGC, CCA/noise, RF control, IQ calibration, power control, radar detection, chain masks, spur masks, CCK/OFDM settings, and per-chain channel-specific windows.
- `SET_VAL`/`GET_VAL` from `hw.h` combine with these masks to patch EEPROM-derived values into default register images in `phy.c`.
- Integration role: `carl9170_get_noisefloor()` reads `AR9170_PHY_REG_CCA`, `AR9170_PHY_REG_CH2_CCA`, `AR9170_PHY_REG_EXT_CCA`, and `AR9170_PHY_REG_CH2_EXT_CCA`; channel setup touches many other registers defined here.
- ABI relevance: register offsets and mask positions are hardware ABI. Any mismatch here corrupts RF programming, power control, or radar/noise interpretation.
- Risk/study note: one macro appears malformed in the visible text: `AR9170_PHY_REG_CAL_MEAS_1(_i)` contains `0x0414 \ +`, which would be worth confirming in the real source because it looks like a line-continuation formatting issue or typo.
