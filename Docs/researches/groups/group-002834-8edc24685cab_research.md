## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/mt7603.h`
Purpose: central MT7603/MT7628 driver header defining device/STA/VIF state, hardware limits, firmware names, and the cross-file function surface for probe, DMA, MAC, MCU, WTBL, RX/TX, and watchdog/reset logic.

Important symbols/configuration:
- Queue/ring sizing and table limits: `MT7603_*_RING_SIZE`, `MT7603_WTBL_*`, `MT7603_MAX_INTERFACES`.
- Firmware/eeprom constants: `MT7603_FIRMWARE_E*`, `MT7628_FIRMWARE_E*`, `MT7603_EEPROM_SIZE`.
- Core structs: `mt7603_sta`, `mt7603_vif`, `mt7603_dev`; note the “must be first” layout constraints for embedded base structs/WCID, which are ABI-critical inside mt76/mac80211.
- Reset/watchdog state is explicit in `enum mt7603_reset_cause` and per-cause counters in `mt7603_dev.reset_cause`.

Dependencies:
- Linux IRQ/time APIs, `mt76.h`, and local register definitions from `regs.h`.
- Strong coupling to mac80211 types like `ieee80211_tx_rate`, `ieee80211_sta`, `ieee80211_vif`, `ieee80211_key_conf`.

Integration role:
- Acts as the shared contract for PCI/SoC frontends plus MAC/MCU/WTBL/DMA implementations.
- Inline helpers `is_mt7603`, `is_mt7628`, `mt7603_irq_enable`, `mt7603_irq_disable` hide common chip and interrupt-mask handling.

Risks:
- Many counters/flags are mutable across IRQ/workqueue/NAPI paths; correct locking (`ps_lock`, mt76 internals) is essential.
- Layout assumptions (“must be first”) mean refactors can silently break container casts.
- Firmware and EEPROM handling are chip-revision-specific; wrong revision detection would mis-route initialization.

Study notes:
- Start from `mt7603_dev` fields to understand runtime state ownership.
- Use the prototypes as a map of implementation areas: probe/registration, DMA, MAC, MCU, WTBL, STA lifecycle.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/pci.c`
Purpose: PCI frontend for MT7603, responsible for device enablement, BAR mapping, DMA mask setup, IRQ registration, and handoff into common device registration.

Important symbols/configuration:
- `mt76pci_device_table` only matches MediaTek PCI ID `0x7603`.
- `mt76pci_probe()` allocates `struct mt7603_dev` via `mt76_alloc_device`, initializes MMIO, reads revision from `MT_HW_CHIPID`/`MT_HW_REV`, disables interrupts, requests shared IRQ, then calls `mt7603_register_device()`.
- `mt76pci_remove()` only calls `mt7603_unregister_device()`; resource lifetime is largely devm/pcim managed.

Dependencies:
- Linux PCI core APIs and mt76 allocation/MMIO helpers.
- Common driver ops exposed from `mt7603.h`.

Integration role:
- Thin transport-specific wrapper around common MT7603 logic.
- Publishes `mt7603_pci_driver` for module registration elsewhere.

Risks:
- Failure path manually calls `mt76_free_device`; that assumes `mt7603_register_device` has not fully transferred cleanup responsibility.
- 32-bit DMA mask is hard-coded; platform constraints are explicit.

Study notes:
- Compare this with `soc.c`: both frontends share almost identical bring-up after MMIO mapping.
- Revision logging is an early clue for firmware/eeprom path selection in common code.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/regs.h`
Purpose: register map and bitfield catalog for MT7603 hardware blocks: MCU remap, HIF/WPDMA, PSE, PHY/AGG/DMA/ARB/TMAC/RMAC/SEC, LPON timing, WTBL layout, MIB counters, LED, EFUSE, and physical address windows.

Important symbols/configuration:
- Address-space partitioning macros such as `MT_HIF()`, `MT_PSE()`, `MT_WF_PHY()`, `MT_WF_AGG()`, `MT_WF_ARB()`, `MT_WF_TMAC()`, `MT_WF_RMAC()`.
- Interrupt/DMA control: `MT_INT_*`, `MT_WPDMA_GLO_CFG_*`, ring bases, scheduler registers.
- WTBL layout is detailed down to word/bit level (`MT_WTBL1_W*`, `MT_WTBL2_W*`, `MT_WTBL_RIUCR*`), which is critical for rate/key/BA programming.
- EEPROM/EFUSE and LED registers expose non-MAC subsystems used during init and board integration.

Dependencies:
- Uses kernel bitfield macros `BIT`, `GENMASK`, and constants from `mt7603.h` for WTBL sizing math.

Integration role:
- Hardware contract consumed by virtually every MT7603 implementation file.
- The PCIe remap constants support indirect access to higher physical register regions.

Risks:
- This file contains visible typos: `GENAMSK` in `MT_WTBL2_W5_FAIL_COUNT_RATE1` and `MT_WTBL2_W13_AVG_RCPI2`. If not defined elsewhere, those macros are compile-breaking.
- Many macros encode overlapping bit semantics; misuse can corrupt WTBL or DMA configuration without type safety.
- Physical/remapped address separation is subtle; callers must know when `mt7603_reg_map()` is required.

Study notes:
- Read by subsystem: DMA/HIF first, then RMAC/TMAC/AGG, then WTBL.
- WTBL definitions pair naturally with rate/key code in MAC implementations.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/soc.c`
Purpose: platform-device frontend for the MT7628 integrated WMAC, mirroring PCI bring-up but sourcing IRQ and MMIO resources from device tree/platform resources.

Important symbols/configuration:
- `of_wmac_match` only matches `"mediatek,mt7628-wmac"`.
- `mt76_wmac_probe()` gets platform IRQ/resource, allocates `mt7603_dev`, initializes MMIO, reads revision, disables interrupts, requests shared IRQ, and registers the device.
- `MODULE_FIRMWARE` entries reference MT7628 firmware names, not MT7603 PCI firmware.

Dependencies:
- Linux platform bus and OF matching.
- Same common mt7603 ops and registration routines as the PCI path.

Integration role:
- SoC transport shim for the integrated wireless block.
- Exports `mt76_wmac_driver` for registration by module glue.

Risks:
- Same common-resource lifetime assumptions as `pci.c`.
- Probe path is nearly duplicated from PCI; future changes can drift between frontends.

Study notes:
- The key distinction from `pci.c` is transport discovery only; most runtime behavior is shared.
- Firmware naming here is the clearest visible indicator of MT7628-specific support.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/Kconfig`
Purpose: Kconfig surface for MT7615-family variants across PCIe, SoC WMAC, USB, and SDIO.

Important symbols/configuration:
- `MT7615_COMMON` selects shared dependencies `WANT_DEV_COREDUMP` and `MT76_CONNAC_LIB`.
- `MT7615E` is the main PCIe driver option and depends on `MAC80211` and `PCI`.
- `MT7622_WMAC` is gated behind `MT7615E`, adds SoC WMAC support, selects `REGMAP`, defaults `y`.
- `MT7663U`/`MT7663S` split USB and SDIO transports via `MT7663_USB_SDIO_COMMON`.

Dependencies:
- MAC80211 plus bus-specific subsystems (`PCI`, `USB`, `MMC`).
- Architecture gate for `MT7622_WMAC`: `ARCH_MEDIATEK || COMPILE_TEST`.

Integration role:
- Controls which objects in `Makefile` are built and which transport backends are reachable.
- Encodes family relationships: MT7615/7663 share common code but diverge by transport.

Risks:
- `MT7622_WMAC` depending on `MT7615E` means the SoC support is structurally tied to PCIe support in this tree layout.
- Feature matrix is split across several symbols; debugging missing code paths requires checking config composition.

Study notes:
- Use alongside `Makefile` to understand which source files are active for each chipset/transport.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/Makefile`
Purpose: object composition for MT7615-family builds, separating common logic from PCIe, USB, and SDIO transport layers.

Important symbols/configuration:
- Top-level objects: `mt7615-common.o`, `mt7615e.o`, `mt7663-usb-sdio-common.o`, `mt7663u.o`, `mt7663s.o`.
- `mt7615-common-y` bundles `main.o init.o mcu.o eeprom.o mac.o debugfs.o trace.o`; `testmode.o` is conditional on `CONFIG_NL80211_TESTMODE`.
- `mt7615e-y` includes PCI/DMA/MMIO files and optionally `soc.o` when `CONFIG_MT7622_WMAC` is enabled.
- `CFLAGS_trace.o := -I$(src)` is a local include-path tweak.

Dependencies:
- Driven entirely by Kconfig symbols from `Kconfig`.

Integration role:
- Defines the compilation boundaries between shared logic and transport-specific glue.
- Shows that `dma.c` and `mac.c` are only in the PCIe/SoC path, not USB/SDIO.

Risks:
- Feature support is object-level, not just runtime-checked; missing symbol combinations can exclude expected implementations.
- Optional `soc.o` being folded into `mt7615e` reinforces the Kconfig coupling noted above.

Study notes:
- This is the quickest map of subsystem ownership: common core vs PCIe vs USB/SDIO.
- If tracing a function, verify it belongs to an object linked for the target transport.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/debugfs.c`
Purpose: debugfs control/inspection surface for MT7615-family devices, exposing register access, runtime PM, SCS, DBDC, queue stats, RF register access, beacon MAC tables, firmware logging, and test hooks.

Important symbols/configuration:
- Simple register accessors: `mt7615_reg_get/set`, `mt7615_rf_reg_get/set`.
- Feature toggles: `scs`, `dbdc`, `fw_debug`, `runtime-pm`, `idle-timeout`, `chip_config`, `reset_test`.
- Read-only diagnostics: `ampdu_stat`, `radio`, `xmit-queues`, `acq`, `runtime_pm_stats`, `sched-quota`.
- `ext_mac_addr` implements custom read/write logic for MUAR table manipulation.

Dependencies:
- Heavy use of mt76/mt7615 helpers: mutex wrappers, MCU init waits, PM helpers, queue structures, RF accessors, device-type predicates.
- Linux debugfs and seq_file APIs.

Integration role:
- Bridges runtime state from MAC/MCU/PM subsystems to userspace debugging.
- `mt7615_init_debugfs()` conditionally tailors entries by chip (`is_mt7615`, `is_mt7663`) and transport (`mt76_is_sdio`).

Risks:
- Debugfs writes can trigger live hardware reconfiguration without much validation beyond basic checks.
- `reset_test` intentionally injects a raw skb into TX queue to exercise recovery paths.
- `ext_mac_addr_write` manipulates MUAR mode and hardware tables directly; malformed input or concurrent usage can surprise normal operation.

Study notes:
- Good entry point for understanding which internal states the driver authors consider operationally important.
- PM behavior is especially visible here via `runtime-pm`, timeout control, and accumulated awake/doze stats.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/dma.c`
Purpose: DMA/ring/NAPI initialization and runtime control for MT7615/MT7622/MT7663 MMIO transports.

Important symbols/configuration:
- Queue setup splits by chip family: `mt7615_init_tx_queues()` vs `mt7622_init_tx_queues_multi()`.
- NAPI pollers `mt7615_poll_tx()` and `mt7615_poll_rx()` are PM-aware: they bail out and schedule wake work if firmware-owned power save blocks access.
- `mt7615_wait_pdma_busy()` uses chip-specific busy conditions for MT7615/7622 vs MT7663.
- DMA scheduler programming diverges in `mt7622_dma_sched_init()` and `mt7663_dma_sched_init()`.

Dependencies:
- mt76 DMA core (`../dma.h`) and Connac PM/IRQ helpers.
- Hardware register definitions and chip predicates from `mt7615.h`.

Integration role:
- Sits between transport probe and higher MAC/MCU logic; ring availability is prerequisite for firmware messaging and data path.
- `mt7615_dma_init()` wires TX/RX rings, NAPI, interrupt masks, then starts DMA.

Risks:
- Queue sizing differs by chip; wrong path selection would misprogram rings.
- Power-management interaction is central: pollers must not touch DMA state while firmware owns the device.
- The code mixes hard-coded “magic” setup values for WPDMA and scheduler registers; correctness depends on chip-specific knowledge not present here.

Study notes:
- Read `dma_init`, `dma_start`, and `dma_cleanup` together as the full lifecycle.
- Track `MT_MCUQ_FWDL` vs `MT_MCUQ_WM`; firmware download and runtime MCU traffic use different queues.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/eeprom.c`
Purpose: EEPROM/OTP/efuse loading and interpretation for MT7615, MT7622, MT7611, and MT7663, including target-power lookup and calibration-data merge logic.

Important symbols/configuration:
- `mt7615_efuse_read()` reads 16-byte OTP blocks through efuse control registers.
- `mt7615_eeprom_init()` orchestrates flash/OTP loading, chip-ID validation, optional OTP fallback, capability parsing, MAC extraction, and override application.
- `mt7615_eeprom_parse_hw_band_cap()` and `mt7615_eeprom_parse_hw_cap()` derive band support and chainmask from EEPROM plus strap pins.
- Power index helpers `mt7615_eeprom_get_target_power_index()` / `mt7615_eeprom_get_power_delta_index()` encode chip/band/channel-group-specific lookup rules.

Dependencies:
- OF helpers for `mediatek,eeprom-merge-otp`.
- EEPROM field offsets/macros from `eeprom.h`.
- Shared mt76 EEPROM helpers and raw register access.

Integration role:
- Provides board-specific identity and RF limits before channel/power setup.
- Supplies calibration data later consumed by MCU channel-switch logic.

Risks:
- OTP merge logic is chip-specific and partially “best effort”; missing calibration bytes can silently skip merge paths.
- `flash_eeprom` naming is subtle: it is set when EEPROM contents validate, not when OTP fallback is used.
- Strap-based NSS detection plus EEPROM TX mask clamping means wrong strap reads affect antenna/chain configuration.

Study notes:
- Read in sequence: raw load -> validation -> capability parse -> calibration merge.
- The target power helpers explain how `init.c` computes channel power tables.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/eeprom.h`
Purpose: EEPROM layout definitions and helper utilities for MT7615-family calibration, power, and capability parsing.

Important symbols/configuration:
- Full EEPROM sizing math: base size plus DCOC and TXDPD appended regions (`MT7615_EEPROM_FULL_SIZE`).
- Offset enum `mt7615_eeprom_field` names key locations for MAC address, NIC config, band config, per-chain target power, and chip-specific maxima.
- `enum mt7615_channel_group` and `mt7615_get_channel_group()` classify 5 GHz channels for power table indexing.
- `mt7615_ext_pa_enabled()` infers whether TSSI is disabled for a band from EEPROM bytes.

Dependencies:
- Includes `mt7615.h`; expects nl80211 band enums and kernel bitfield helpers.

Integration role:
- Shared constant source for EEPROM parsing, txpower initialization, and DPD/DCOC application.
- Inline helpers reduce duplicated channel-group logic in `eeprom.c` and MCU power code.

Risks:
- Offsets are magic-number heavy and chip-family dependent; wrong table selection would skew power programming.
- `mt7615_ext_pa_enabled()` reads `MT_EE_NIC_CONF_1 + 1`, which is compact but easy to misread during maintenance.

Study notes:
- Pair this with `eeprom.c`; this file is the schema, `eeprom.c` is the policy.
- The “full size” math matters because calibration blobs are appended after the base EEPROM image.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/init.c`
Purpose: device/PHY/wiphy initialization for MT7615-family hardware, including thermal hwmon, MAC defaults, regulatory txpower refresh, DBDC capability shaping, LED control, and secondary-PHY registration.

Important symbols/configuration:
- Thermal support: `mt7615_thermal_init()` registers `temp1_input` hwmon attribute backed by `mt7615_mcu_get_temperature()`.
- Hardware bring-up: `mt7615_init_work()` pushes EEPROM to firmware, initializes MAC/PHY, clears WTBL state, and finalizes offload capability setup.
- Wiphy shaping: `mt7615_init_wiphy()` sets queue counts, scan limits, iface combinations, supported features, antenna/stream limits, and radiotap/VHT flags.
- DBDC helpers `mt7615_cap_dbdc_enable/disable()` and `mt7615_register_ext_phy()` manage dual-band split and secondary PHY lifecycle.

Dependencies:
- mac80211/wiphy APIs, hwmon, mt76 common helpers, MCU/MAC/eeprom interfaces.
- Several chip predicates: `is_mt7615`, `is_mt7663`, `is_mt7622`.

Integration role:
- Converts low-level EEPROM/capability data into mac80211-visible hardware capabilities.
- `mt7615_init_device()` is the main runtime state constructor for works, timers, waitqueues, PM, coredump, and optional testmode hooks.

Risks:
- DBDC changes alter antenna masks and 160 MHz capabilities dynamically; ordering matters to avoid inconsistent wiphy state.
- `mt7615_wait_for_mcu_init()` gates many paths by flushing `mcu_work`; callers assume this is safe from their context.
- LED programming uses remapped physical LED registers and runtime PM references.

Study notes:
- `init_device`, `init_work`, and `register_ext_phy` are the core lifecycle trio.
- Regulatory notifier is important: txpower tables are recomputed and, with offload firmware, pushed back into firmware.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/mac.c`
Purpose: main MT7615-family MAC datapath and maintenance logic: RX parsing, TX descriptor/status handling, WTBL/rate/key programming, airtime accounting, adaptive sensitivity, survey/MIB updates, DFS radar control, PM work, and coredump aggregation.

Important symbols/configuration:
- Static DFS radar spec tables (`etsi_radar_specs`, `fcc_radar_specs`, `jp_radar_specs`) drive region-specific detection thresholds.
- RX path centerpiece is `mt7615_mac_fill_rx()`, which parses hardware RX descriptors/groups, decryption metadata, A-MSDU state, PHY rate info, checksum offload, and mesh header-translation reversal.
- TX path centers on `mt7615_mac_write_txwi()`, `mt7615_fill_txs()`, `mt7615_mac_add_txs()`, and token-free handling for completion.
- WTBL state management includes rate updates, key programming, BA sequence retrieval, and per-STA airtime polling.

Dependencies:
- Strongly coupled to `mac.h` bitfields, MCU helpers, mt76 queue/token/status APIs, and mac80211 RX/TX semantics.
- Uses kernel timing/workqueue/coredump APIs.

Integration role:
- Owns the hot path between DMA RX/TX buffers and mac80211-visible packets/status.
- Provides periodic maintenance via `mt7615_mac_work()`, PM helpers, survey updates, and DFS transitions.
- Exposes exported helpers used from `main.c`, `debugfs.c`, and MCU code.

Risks:
- Descriptor parsing is dense and error-prone; many early `-EINVAL` exits drop packets on malformed or unsupported metadata.
- Header translation reversal for mesh is delicate and mutates skb layout based on RXD state.
- Rate-set tracking uses TSF and dual-buffered `rateset[]`; races or timestamp mismatches can skew tx status accounting.
- DFS and PM logic interact with firmware state machines; failures can leave stale state bits.

Study notes:
- Best studied in slices: RX parse, TXWI/TXS, WTBL/rates, maintenance/PM, DFS.
- Many runtime counters in `struct mt7615_phy` are refreshed here, not in control-plane code.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/mac.h`
Purpose: descriptor schema and MAC-local data definitions for MT7615-family RX/TX formats, TX status, DFS pattern structs, and WTBL address helper.

Important symbols/configuration:
- RX descriptor groups: `MT_RXD*`, `MT_RXV*` define the hardware packet metadata consumed by `mac.c`.
- TX descriptor/status fields: `MT_TXD*`, `MT_TXS*`, rate encoding macros `MT_TX_RATE_*`.
- Enumerations classify header format, packet type, MCU queue indices, and PHY bandwidth.
- DFS structs `mt7615_dfs_pulse`, `mt7615_dfs_pattern`, `mt7615_dfs_radar_spec` define the in-memory format used for radar configuration.
- `mt7615_mac_wtbl_addr()` computes per-WCID WTBL base.

Dependencies:
- Assumes `struct mt7615_dev` and MT76 register macros are visible via `mt7615.h`.

Integration role:
- Binary layout contract for descriptor encoding/decoding in `mac.c` and beacon offload/MCU packaging in `mcu.c`.
- Encodes the hardware-facing ABI of the data path.

Risks:
- Bitfield definitions must exactly match silicon format; small errors would corrupt RX/TX interpretation globally.
- Some macros have overloaded meaning across chips/transports; callers must know whether MT7663/USB differences apply.

Study notes:
- Keep this open while reading `mac.c`; almost every complex parse/write path is a direct application of these fields.
- The file is declarative, but it defines most of the driver’s hardware packet ABI.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/main.c`
Purpose: mac80211-facing control-plane implementation for MT7615-family: start/stop, interface and station lifecycle, channel changes, key setup, filtering, BA actions, scanning, ROC, suspend/resume, and `ieee80211_ops` registration.

Important symbols/configuration:
- `mt7615_ops` is the main mac80211 vtable exported at file end.
- `mt7615_start()` / `mt7615_stop()` coordinate firmware PM state, MAC enable, NF measurement enable, delayed work, and band-specific bring-up/teardown.
- Interface handling (`mt7615_add_interface` / `remove_interface`) allocates OMAC and WCID resources, updates masks, and pushes dev/BSS info to firmware.
- `mt7615_set_channel()` applies DCOC/DPD, channel switch, timing, DFS detector state, SKU enable, and counter reset.

Dependencies:
- Extensive use of helpers from `mac.c`, `mcu.c`, mt76 PM/scan/key helpers, and mac80211 callbacks.
- Uses OMAC/WTBL constants and DBDC helpers defined elsewhere.

Integration role:
- This is the policy/control glue between mac80211 and the lower MT7615 subsystems.
- Most externally visible behavior changes land here first, then fan out into MCU or MAC helpers.

Risks:
- Multiple state machines overlap: running/suspend/scan/ROC/PM/DBDC. Ordering bugs here can strand firmware or queues.
- Key handling explicitly refuses some cipher/interface combinations; fallback behavior depends on mac80211 software crypto expectations.
- `get_omac_idx()` and interface-mask allocation encode hardware slot policy; resource exhaustion is possible even below mac80211 interface limits.

Study notes:
- Read with `init.c` and `mcu.c`: `main.c` decides when operations happen, the others define how.
- The `ieee80211_ops` table is the best high-level map of driver responsibilities.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/mcu.c`
Purpose: MCU transport, firmware loading, power-ownership control, event dispatch, and command construction for MT7615/MT7622/MT7663.

Important symbols/configuration:
- Message framing/parsing: `mt7615_mcu_fill_msg()`, `mt7615_mcu_parse_response()`, `mt7615_mcu_send_message()`.
- Firmware paths diverge by chip/firmware generation:
  - MT7615: ROM patch + N9 + CR4.
  - MT7622: patch + N9 only.
  - MT7663: v3-style region trailers and optional offload firmware selection via module param `prefer_offload_fw`.
- `struct mt7615_mcu_ops` tables (`wtbl_update_ops`, `sta_update_ops`, `uni_update_ops`) abstract firmware-generation differences in BSS/STA/BA/update flows.
- Event handling covers radar, CSA, scan completion, ROC, beacon loss, BSS absence, firmware logs, and coredump streaming.

Dependencies:
- Firmware loader APIs, mt76 MCU core, Connac helper builders, EEPROM/mac definitions, PM register control, and some SoC regmap hooks (`mt7622_trigger_hif_int`).

Integration role:
- It is the control-plane backend for almost every high-level action in `main.c` and `init.c`.
- Also owns firmware/driver power ownership transitions (`drv_pmctrl`, `fw_pmctrl`) used by runtime PM.

Risks:
- Firmware generation selection changes both image names and control protocol (`mcu_ops` table); a mismatch would break most runtime operations.
- Many commands are chip-specific and rely on packed structs with exact layout.
- Firmware download/startup paths use strict state polls and semaphore control; failures can leave the device partially initialized.
- MT7663 offload firmware choice is runtime-configurable by module param, which affects behavior surface substantially.

Study notes:
- Best read as layers:
  1. MCU message framing/parsing.
  2. Firmware load/init.
  3. Event dispatch.
  4. High-level command helpers for EEPROM, channel, BA, beacon offload, PM, DFS, power tables.
- The `mcu_ops` indirection is the key to understanding how one codebase supports multiple firmware protocols.
