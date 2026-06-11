## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76_connac_mcu.c`
- Purpose: shared ConnAC/ConnAC2/ConnAC3 MCU helper implementation for MediaTek `mt76` drivers. It builds firmware commands, TLVs, scan requests, BSS/STA/WTBL updates, suspend/WoWLAN offload messages, register access, power tables, and firmware/patch download flows.
- Important symbols: `mt76_connac_mcu_*` request builders and senders; `mt76_connac_get_phy_mode[_v2|_ext]`; STA/WTBL TLV builders such as `mt76_connac_mcu_sta_tlv`, `mt76_connac_mcu_wtbl_ht_tlv`; firmware loaders `mt76_connac2_load_ram` / `mt76_connac2_load_patch`; transport header builder `mt76_connac2_mcu_fill_message`.
- Dependencies: Linux firmware API, `sk_buff`, mac80211/cfg80211 station/channel structures, transport helpers like `mt76_mcu_send_msg`, `mt76_mcu_skb_send_msg`, `__mt76_mcu_send_firmware`, WED hooks, and many SoC predicates (`is_connac2`, `is_mt7925`, `is_mt799x`, etc.) from included headers.
- Integration role: this is the protocol glue between higher-level wireless state and firmware ABI. Device-specific drivers reuse these exported helpers instead of duplicating TLV formats and command IDs.
- Risks: heavy reliance on packed struct layouts and exact endian conversion; many model-specific branches choose different command IDs or behaviors; scan and power-limit builders contain hardcoded channel lists and magic constants; error handling is mostly per-message and assumes firmware ABI stays stable.
- Study notes: the file is best read in clusters: firmware bootstrap/download, BSS/STA/WTBL TLV assembly, scan/offload/WoWLAN flows, tx-power table construction, then low-level command framing. Watch for “v1 vs connac2+” split points because semantics often change there.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76_connac_mcu.h`
- Purpose: central MCU ABI header for ConnAC-family drivers. It defines command/event IDs, TLV tags, packed wire structs, bitfields, helper macros, and prototypes used by `mt76_connac_mcu.c` and consuming drivers.
- Important symbols: command construction macros `MCU_CMD`, `MCU_EXT_CMD`, `MCU_UNI_CMD`, `MCU_CE_CMD`; descriptor structs `mt76_connac2_mcu_txd`, `mt76_connac2_mcu_uni_txd`, `mt76_connac2_mcu_rxd`; STA/WTBL/BSS TLVs; firmware/patch trailer structs; phy mode and HE capability bit definitions.
- Dependencies: `mt76_connac.h` plus core kernel bitfield/endian/mac80211 types. The header assumes exact hardware ABI packing via `__packed` and alignment annotations.
- Integration role: establishes the binary contract for host<->firmware communication and provides reusable allocation/helpers like `mt76_connac_mcu_alloc_sta_req`, `mt76_connac_mcu_get_wlan_idx`, and cipher/download-mode translation.
- Risks: ABI fragility is high. Many enums and tag values are firmware-facing; changing field order/size breaks runtime. Size macros such as `MT76_CONNAC_STA_UPDATE_MAX_SIZE` encode buffer assumptions that callers depend on.
- Study notes: use this as the lookup table while reading the `.c` file. The command macros and TLV structs explain most of the “magic numbers” emitted by helper functions.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/Kconfig`
- Purpose: Kconfig entry point for the MT76x0 subset, defining common code and transport-specific drivers.
- Important symbols/configuration: `MT76x0_COMMON`, `MT76x0U`, `MT76x0E`; dependencies on `MAC80211`, `USB`, and `PCI`; selection of shared `MT76x02_LIB` and USB support `MT76x02_USB`.
- Dependencies: Linux Kconfig system and the shared `mt76x02` library configuration.
- Integration role: controls which objects from `Makefile` are built and whether the MT76x0 USB or PCIe drivers appear in the kernel.
- Risks: `MT76x0_COMMON` is an internal tristate without prompt, so build composition depends on the selects being correct.
- Study notes: the split is clean: common logic lives in shared objects, transport code in `usb*.o` or `pci*.o`.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/Makefile`
- Purpose: maps Kconfig symbols to object files for the MT76x0 driver family.
- Important symbols/configuration: `mt76x0-common-y := init.o main.o eeprom.o phy.o`; `mt76x0u-y := usb.o usb_mcu.o`; `mt76x0e-y := pci.o pci_mcu.o`.
- Dependencies: Linux kbuild object aggregation and the Kconfig symbols from the sibling `Kconfig`.
- Integration role: expresses the architectural split between common radio logic and bus-specific bring-up/MCU transport.
- Risks: object membership is the real compilation boundary; adding code to the wrong aggregate changes which transport builds it.
- Study notes: useful as a high-level module map before reading source.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/eeprom.c`
- Purpose: EEPROM/efuse loading and calibration-data interpretation for MT76x0 devices.
- Important symbols: `mt76x0_eeprom_init`, `mt76x0_load_eeprom`, `mt76x0_check_eeprom`, `mt76x0_read_rx_gain`, `mt76x0_get_tx_power_per_rate`, `mt76x0_get_power_info`; helpers for chip capability, temperature offset, and frequency offset.
- Dependencies: shared `mt76x02` EEPROM and PHY helpers, MTD/OF/ethernet kernel APIs, `mt76x0.h`/`eeprom.h`, and raw EEPROM field macros from imported headers.
- Integration role: fills `dev->mphy` capabilities, MAC address, calibration offsets, per-rate power tables, and per-channel power limits used later by PHY/channel setup and registration.
- Risks: extensive dependence on raw EEPROM field validity checks and magic offsets; fallback behavior is heuristic; wrong EEPROM contents can silently degrade capability/power handling; several paths special-case MT7630 and TSSI-enabled devices.
- Study notes: the file converts opaque EEPROM blobs into driver state. Track three outputs: hardware caps, calibration offsets, and transmit power data.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/eeprom.h`
- Purpose: small public interface for MT76x0 EEPROM helpers plus a few local utility inlines.
- Important symbols: `MT76X0U_EE_MAX_VER`, `MT76X0_EEPROM_SIZE`, `s6_to_s8`, `mt76x0_tssi_enabled`, and function prototypes for EEPROM/power helpers.
- Dependencies: shared `mt76x02_eeprom.h` definitions and `mt76x02_dev`.
- Integration role: exposes the EEPROM-derived calibration API to init/PHY code and centralizes tiny data-format helpers.
- Risks: `s6_to_s8` assumes EEPROM power fields are 6-bit signed values; misuse on other encodings would be wrong.
- Study notes: this header is mostly semantic glue; `mt76x0_tssi_enabled` is a key branch point in power-calibration logic.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/init.c`
- Purpose: hardware initialization and registration path for the common MT76x0 code.
- Important symbols: `mt76x0_chip_onoff`, `mt76x0_mac_stop`, `mt76x0_init_hardware`, `mt76x0_register_device`; local routines for BBP reset, BBP init, MAC register programming, and channel-power initialization.
- Dependencies: common register tables from `initvals*.h`, MCU helper `mt76x02_mcu_function_select`, EEPROM init, PHY init, and shared mt76x02 MAC/key/WCID setup routines.
- Integration role: brings the chip from reset to a configured MAC/BBP/PHY state, then registers it with mac80211 and prepares per-band tx-power limits.
- Risks: ordering is critical; many steps assume the prior one completed successfully. Register programming is table-driven and opaque. `mt76x0_mac_stop` uses hardcoded register offsets and polling loops.
- Study notes: read as a boot sequence: power/reset, MAC tables, BBP tables, key/WCID zeroing, EEPROM load, PHY init, mac80211 registration.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/initvals.h`
- Purpose: static BBP switch table keyed by band/bandwidth.
- Important symbols: `mt76x0_bbp_switch_tab`, entries of `struct mt76x0_bbp_switch_item` pairing RF mode masks with BBP register/value writes.
- Dependencies: `phy.h` for RF band/width flags and `MT_BBP(...)` register macros from included headers.
- Integration role: consumed by initialization and runtime channel-setting code to apply band/bandwidth-specific BBP tuning.
- Risks: pure magic constants; correctness depends on exact register semantics and matching mask logic in callers.
- Study notes: treat this as calibration data, not algorithmic logic. The caller’s filter expression determines which rows become active.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/initvals_init.h`
- Purpose: static initialization register tables for MAC, BBP, and DCOC setup.
- Important symbols: `common_mac_reg_table`, `mt76x0_mac_reg_table`, `mt76x0_bbp_init_tab`, `mt76x0_dcoc_tab`.
- Dependencies: shared register macros and `struct mt76_reg_pair`.
- Integration role: these tables are bulk-written during early hardware init to establish baseline MAC/BBP behavior before higher-level calibration.
- Risks: table edits are high-risk because there is little self-documentation and no validation beyond hardware behavior.
- Study notes: useful mainly to know what is table-driven versus computed. The comments around the tables carry more meaning than the values themselves.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/initvals_phy.h`
- Purpose: large static RF/PLL/SDM configuration dataset for MT76x0 PHY bring-up and channel programming.
- Important symbols: central/channel-zero RF tables, bandwidth/band switch tables, frequency plans `mt76x0_frequency_plan` and `mt76x0_sdm_frequency_plan`, SDM channel list, external-PA overrides.
- Dependencies: `struct mt76_reg_pair`, `struct mt76x0_rf_switch_item`, `struct mt76x0_freq_item`, and RF-mode flags from `phy.h`.
- Integration role: provides the raw per-bank/per-channel constants used by `phy.c` to program RF state, PLL parameters, bandwidth transitions, and PA behavior.
- Risks: this is effectively firmware-like tuning data in C headers. Any mismatch between table selection logic and channel/band interpretation can break RF bring-up. The file is dense with magic numbers and duplicated-looking channel rows.
- Study notes: do not read linearly first. Start from the call sites in `phy.c` (`mt76x0_phy_set_chan_rf_params`, `mt76x0_phy_rf_init`) to understand which tables are used for which phase.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/main.c`
- Purpose: small common runtime control layer handling channel changes, SAR power updates, and mac80211 config changes.
- Important symbols: `mt76x0_set_channel`, `mt76x0_set_sar_specs`, `mt76x0_config`.
- Dependencies: mac80211 config callbacks, shared `mt76` SAR helpers, and PHY/channel functions in `phy.c` and `mt76x02`.
- Integration role: bridges mac80211 change notifications to hardware actions while holding the device mutex where needed.
- Risks: monitor filter logic is easy to misread because it toggles `PROMISC` based on `IEEE80211_CONF_MONITOR`; channel updates are split between `mt76_update_channel` and later guarded work.
- Study notes: this is the control-plane glue, not the heavy logic. Most real work is delegated into shared code or PHY-specific helpers.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/mcu.h`
- Purpose: MT76x0-local MCU definitions layered on top of the generic `mt76x02_mcu` interface.
- Important symbols: MCU memory-map constants `MT_MCU_IVB_SIZE`, `MT_MCU_DLM_OFFSET`, RF MMIO window `MT_MCU_MEMMAP_RF`, `enum mcu_calibrate`, transport init prototypes `mt76x0e_mcu_init` / `mt76x0u_mcu_init`, and `mt76x0_firmware_running`.
- Dependencies: `../mt76x02_mcu.h` and device register macros.
- Integration role: gives bus-specific firmware loaders and PHY code a shared view of calibration opcodes and memory layout.
- Risks: calibration enum values are firmware ABI. The `mt76x0_firmware_running` check is a single-register convention.
- Study notes: the important part is the calibration opcode list; `phy.c` uses these values heavily via `mt76x02_mcu_calibrate`.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/mt76x0.h`
- Purpose: top-level local header for the MT76x0 driver family.
- Important symbols: firmware path constants, transport helpers `is_mt7610e` / `is_mt7630`, and prototypes for init/config/PHY functions.
- Dependencies: Linux device/mac80211 headers, shared `mt76x02.h`, and local `eeprom.h`.
- Integration role: defines the public surface of the MT76x0 subset and exposes a few chip/transport predicates used across source files.
- Risks: chip detection is intentionally simple and tied to `mt76_chip()` values; transport-specific behavior hangs off these helpers.
- Study notes: use this header as the “module API” overview for the subset.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/pci.c`
- Purpose: PCIe transport driver for MT76x0E devices, including probe/remove, mac80211 ops, start/stop, suspend/resume, and initial registration.
- Important symbols: `mt76x0e_ops`, `mt76x0e_probe`, `mt76x0e_init_hardware`, `mt76x0e_register_device`, suspend/resume paths, and PCI ID table for `0x7610/0x7630/0x7650`.
- Dependencies: PCI core, mt76 core allocation/MMIO helpers, shared mt76x02 TX/RX/mac80211 callbacks, local MCU init, and common MT76x0 hardware init/register functions.
- Integration role: owns the PCIe lifecycle and wires the common radio logic into the bus-specific DMA/interrupt environment.
- Risks: shutdown/resume ordering is delicate; DMA, NAPI, and worker enable/disable must stay consistent. Some hardware special-casing is keyed directly on chip IDs and EEPROM bits.
- Study notes: the file mostly composes existing helpers. Focus on lifecycle transitions rather than packet logic.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/pci_mcu.c`
- Purpose: PCIe firmware loading and MCU initialization for MT76x0E.
- Important symbols: `mt76x0e_load_firmware`, `mt76x0e_mcu_init`, `MT_MCU_IVB_ADDR`.
- Dependencies: Linux firmware API, `mt76x02_fw_header` parsing from shared headers, MMIO copy helpers `mt76_wr_copy`, polling helpers, and PCIe-specific MCU bootstrap registers/semaphore.
- Integration role: uploads ILM/IVB/DLM images, triggers MCU start, installs `mt76_mcu_ops`, and marks the MCU as running for later PHY/RF command paths.
- Risks: file-size/header validation is minimal but exact; combo-chip path slices IVB out of ILM and uses a hardware semaphore that must always be released; startup is register/poll based and fragile.
- Study notes: this is the transport-specific boot path counterpart to the generic ConnAC firmware loaders in the other file set.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/phy.c`
- Purpose: core MT76x0 PHY/RF control implementation: RF CSR access, channel/bandwidth programming, power calibration, AGC updates, temperature/TSSI handling, and periodic calibration work.
- Important symbols: RF accessors `mt76x0_rf_*`; channel path `mt76x0_phy_set_channel`; init path `mt76x0_phy_init` / `mt76x0_phy_rf_init`; calibration routines `mt76x0_phy_calibrate`, `mt76x0_phy_tssi_*`, `mt76x0_phy_temp_sensor`, `mt76x0_phy_calibration_work`.
- Dependencies: shared `mt76x02` PHY/MCU helpers, EEPROM-derived calibration state, large static tables from `initvals*.h`, mutex-protected direct RF CSR access for MMIO, and MCU register-pair proxy access for USB.
- Integration role: this is the main radio-control engine for MT76x0. It turns channel definitions and EEPROM state into concrete BBP/RF/MAC programming and ongoing recalibration.
- Risks: high complexity and many hardware-specific branches. USB and MMIO use different RF access mechanisms. Channel computation includes center-channel/group-index math and table selection with little validation. TSSI and temperature paths are numerically delicate and packed with fixed-point constants.
- Study notes: separate concerns when studying: low-level RF access, static-table application, channel programming, tx-power/TSSI math, and delayed calibration work. The call graph from `mt76x0_set_channel` is a good entry point.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/phy.h`
- Purpose: local PHY/RF metadata header defining RF-mode flags, RF register encoding helpers, masks, and small table record types.
- Important symbols: RF band/width flags, `MT_RF(bank, reg)` encoding, PLL-related masks, and table structs `mt76x0_bbp_switch_item`, `mt76x0_rf_switch_item`, `mt76x0_freq_item`, `mt76x0_rate_pwr_*`.
- Dependencies: shared register-pair types and kernel bit macros.
- Integration role: supplies the type system and symbolic constants required by `phy.c` and the large initialization headers.
- Risks: semantics are mostly implicit; misuse of `bw_band` bitmasks would silently select wrong rows from the static tables.
- Study notes: this header is the legend for decoding the RF table headers and selection logic.
