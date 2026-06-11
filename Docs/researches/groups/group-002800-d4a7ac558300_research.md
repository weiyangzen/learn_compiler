## `sources/bpf-next/drivers/net/wireless/intel/iwlegacy/common.h`
- Purpose: central header for the `iwlegacy` DVM-era Intel driver; it defines the driver’s main state object (`struct il_priv`), DMA queue models, EEPROM/NVM layout, firmware image descriptors, station/rate-control state, calibration state, interrupt/status bits, and most cross-file function prototypes.
- Important symbols/configuration: `struct il_priv` is the integration hub; `struct il_ops` virtualizes hardware-family differences; `struct il_cfg` carries per-device configuration; queue/RX/TX primitives (`struct il_queue`, `struct il_tx_queue`, `struct il_rx_queue`, `struct il_tfd`) describe DMA ABI; EEPROM constants and packed structs (`struct il_eeprom_*`) define on-device binary layout; rate-control enums/macros and `struct il_lq_sta` define the legacy RS algorithm state.
- Dependencies/integration: includes Linux PCI/interrupt/LED/mac80211 headers plus local `commands.h`, `csr.h`, `prph.h`; almost every `.c` file will depend on this contract, and inline helpers here wrap register access, queue bookkeeping, station lookup, interrupt masking, and state-bit tests.
- Risks/study notes: this file mixes policy, hardware ABI, and inline MMIO helpers, so silent breakage is easy if a packed struct, queue size, status bit, or register access path changes. There are duplicated-looking semaphore timeout macros (`IL_EEPROM_*` and later `EEPROM_*`), heavy compile-time feature branching, and many invariants assumed but only documented in comments (power-of-two queue sizes, firmware command sizes, lock ordering, endian-sensitive EEPROM data).

## `sources/bpf-next/drivers/net/wireless/intel/iwlegacy/csr.h`
- Purpose: defines CSR/HBUS register offsets and bitfields for device control, interrupt handling, EEPROM access, GP control, and indirect internal-memory/peripheral access.
- Important symbols/configuration: `CSR_INT*`, `CSR_FH_INT_*`, `CSR_GP_CNTRL_*`, `CSR_RESET_*`, `CSR_EEPROM_*`, `HBUS_TARG_*`; `CSR_INI_SET_MASK` is the core interrupt enable mask; comments distinguish CSR registers (direct PCI access) from HBUS/internal resources (require NIC access).
- Dependencies/integration: consumed by `common.h` inline MMIO helpers and low-level PCI/power/interrupt code. The constants are ABI-critical because they encode the exact hardware register layout.
- Risks/study notes: comments carry operational rules not enforced by types, especially when to use `_il_rd/_il_wr` vs `il_rd/il_wr`. Misusing CSR vs HBUS paths, or forgetting wake/access sequencing, would create hard-to-debug hangs or invalid register reads.

## `sources/bpf-next/drivers/net/wireless/intel/iwlegacy/debug.c`
- Purpose: implements `iwlegacy` debugfs exposure and packet/interrupt statistics helpers.
- Important symbols/configuration: `il_update_stats()` classifies TX/RX frames into management/control/data counters; many `il_dbgfs_*_read/write` handlers expose NVM, SRAM, stations, channels, status bits, interrupt stats, queues, calibration state, RXON flags, watchdog timeout, forced reset, etc.; registration is centralized in `il_dbgfs_register()`.
- Dependencies/integration: depends on `struct il_priv` state from `common.h`, debugfs/kernel file APIs, mac80211 frame helpers, EEPROM helpers, target-memory accessors, and per-hardware debugfs callbacks via `il->debugfs_ops`.
- Risks/study notes: most handlers read shared driver state without explicit locking, acceptable for debugfs but potentially inconsistent. Some buffer sizing is heuristic, and write handlers parse simple user text inputs with minimal validation. `wd_timeout` mutates `il->cfg->wd_timeout`, so config is not purely static at runtime.

## `sources/bpf-next/drivers/net/wireless/intel/iwlegacy/iwl-spectrum.h`
- Purpose: defines compact 802.11h/spectrum-measurement report/request structs and bitfields used by the legacy driver.
- Important symbols/configuration: `IEEE80211_BASIC_MAP_*`, `IEEE80211_MEASUREMENT_*`, report types (`IEEE80211_REPORT_BASIC/CCA/RPI`), and packed structs `ieee80211_basic_report` / `ieee80211_measurement_params`.
- Dependencies/integration: standalone protocol-layout header; likely used where spectrum notifications/measurements are parsed or emitted.
- Risks/study notes: purely binary/protocol definitions, so packing and field widths matter. There is no behavior here; study should focus on how these structs line up with firmware/mac80211 paths elsewhere.

## `sources/bpf-next/drivers/net/wireless/intel/iwlegacy/prph.h`
- Purpose: defines internal peripheral-register layout and scheduler/bootstrap/power-management constants for legacy devices.
- Important symbols/configuration: APMG power regs, BSM bootstrap loader regs (`BSM_WR_*`, `BSM_DRAM_*`, `BSM_SRAM_LOWER_BOUND`), and 4965 scheduler registers/offsets (`IL49_SCD_*`, `SCD_WIN_SIZE`, translation table/context offsets). Comments document the firmware boot flow and scheduler modes.
- Dependencies/integration: used via indirect peripheral access (`HBUS_TARG_PRPH_*` from `csr.h`), with `common.h` providing the MMIO wrappers. It underpins firmware loading, resume/save-restore, and HT aggregation queue setup.
- Risks/study notes: many semantics live only in comments, especially BSM boot sequencing and scheduler SRAM initialization. This header is effectively firmware/hardware ABI documentation; incorrect offsets, masks, or queue-mode assumptions would corrupt bring-up or aggregation behavior.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/Kconfig`
- Purpose: top-level configuration menu for the modern `iwlwifi` stack, its opmodes, debug features, and MEI companion module.
- Important symbols/configuration: `IWLWIFI` base tristate; opmodes `IWLDVM`, `IWLMVM`, `IWLMLD`; optional `IWLWIFI_KUNIT_TESTS`, `IWLWIFI_LEDS`, `IWLWIFI_DEBUG`, `IWLWIFI_DEBUGFS`, `IWLWIFI_DEVICE_TRACING`; `IWLWIFI_OPMODE_MODULAR` is a derived helper bool.
- Dependencies/integration: gates which objects in the Makefile are compiled and which runtime capabilities exist. `IWLMEI` is separate and explicitly marked `BROKEN`.
- Risks/study notes: this file shows the architectural split: common transport plus DVM/MVM/MLD opmodes. Debugging and tracing codepaths are heavily compile-time gated, so research on a runtime feature must check the relevant Kconfig path first.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/Makefile`
- Purpose: defines build composition of the modern `iwlwifi` module and its subdirectories.
- Important symbols/configuration: `iwlwifi-objs` assembles common core, PCIe transport, firmware helpers, NVM/PHY/debug pieces; conditional object inclusion uses `CONFIG_IWLDVM`, `CONFIG_IWLMVM`, `CONFIG_IWLMLD`, `CONFIG_ACPI`, `CONFIG_EFI`, `CONFIG_IWLWIFI_DEBUGFS`, `CONFIG_IWLWIFI_DEVICE_TRACING`; subdirs `dvm/`, `mvm/`, `mei/`, `mld/`, `tests/` are built separately.
- Dependencies/integration: reflects the layering seen in Kconfig: one shared base module plus per-opmode modules and per-generation config tables under `cfg/`.
- Risks/study notes: the `cfg/*.o` files are compiled conditionally by opmode, so “device support exists” depends on both file presence and Kconfig selection. `CFLAGS_pcie/drv.o += -Wno-override-init` hints that some config tables intentionally rely on designated initializer override patterns.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/1000.c`
- Purpose: device-configuration table for 1000/100 series DVM hardware.
- Important symbols/configuration: firmware API ranges, EEPROM/NVM version constants, firmware filename prefixes, `iwl1000_base`, `iwl1000_eeprom_params`, `iwl1000_mac_cfg`, and RF config instances such as `iwl1000_bgn_cfg`, `iwl100_bg_cfg`; `MODULE_FIRMWARE()` advertises required `.ucode` blobs.
- Dependencies/integration: depends on `iwl-config.h` and `iwl-agn-hw.h`; these exported config structs are matched by PCI ID tables elsewhere to instantiate device-specific behavior on top of the shared DVM stack.
- Risks/study notes: macros like `IWL_DEVICE_1000` and `IWL_DEVICE_100` centralize repeated fields, so differences are easy to miss. Study the deltas: LED mode, HT support, SISO diversity, and firmware/NVM version gating.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/2000.c`
- Purpose: device-configuration table for 2000/2030/105/135 DVM hardware.
- Important symbols/configuration: per-family API ranges and EEPROM versions, `iwl2000_base` vs `iwl2030_base`, shared enhanced-TX-power EEPROM params, `iwl*_mac_cfg` entries, and RF configs such as `iwl2000_2bgn_cfg`, `iwl2030_2bgn_cfg`, `iwl105_bgn_cfg`, `iwl135_bgn_cfg`.
- Dependencies/integration: includes `dvm/commands.h` “needed for BT for now”, indicating some config needs command definitions tied to DVM Bluetooth coexistence support.
- Risks/study notes: families share a lot of structure but differ in watchdog timeouts, LED compensation, and diversity flags. Macro-based device templates reduce duplication but make auditing per-SKU behavior dependent on reading both the base params and the final struct initializers.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/22000.c`
- Purpose: MAC configuration for 22000-generation MVM hardware.
- Important symbols/configuration: fixed firmware API 77, shared base params `iwl_22000_base` with 512 queues, SMEM offsets, checksum offload features, monitor register descriptors, GP2 address, D3 debug buffer settings; multiple `iwl_mac_cfg` variants tune integrated vs discrete and XTAL/LTR latency behavior.
- Dependencies/integration: depends on `iwl-config.h`, `iwl-prph.h`, and `fw/api/txq.h`; it contributes transport/firmware limits for devices later combined with RF configs and PCI match tables.
- Risks/study notes: this file is mostly transport/platform tuning rather than RF capability. The multiple latency-specific `iwl_mac_cfg` variants suggest platform-clock/power integration is a primary differentiation point.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/5000.c`
- Purpose: device-configuration table for 5000/5100/5300/5350/5150 DVM hardware.
- Important symbols/configuration: family-specific API/NVM version macros, `iwl5000_base`, regulatory band layout via `iwl5000_eeprom_params`, `iwl5000_mac_cfg` / `iwl5150_mac_cfg`, and RF configs that override antenna masks, HT40 band support, and WiMAX coexistence.
- Dependencies/integration: shared DVM config layer on top of `iwl-config.h`/`iwl-agn-hw.h`; exported strings name user-visible adapters.
- Risks/study notes: some configs intentionally override EEPROM-provided antenna data (`iwl5300_agn_cfg` comment says EEPROM info is wrong). That makes these tables authoritative over hardware-reported capability in at least some SKUs.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/6000.c`
- Purpose: device-configuration table for 6000/6050/6150/6005/6030/6035/130-era DVM hardware.
- Important symbols/configuration: several base-param structs (`iwl6000_base`, `iwl6050_base`, `iwl6000_g2_base`), enhanced-TX-power EEPROM params, many device-template macros, and many RF configs spanning HT-capable/non-HT and WiMAX/non-WiMAX variants.
- Dependencies/integration: includes `dvm/commands.h` for current Bluetooth-related needs; exports both MAC-family configs and RF configs consumed by later registration tables.
- Risks/study notes: this file has many closely related SKUs with only small field deltas. The research focus should be on which template macro each RF config uses, because that determines firmware prefix, API window, NVM versions, antenna masks, and LED behavior.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/7000.c`
- Purpose: device-configuration table for first-generation MVM-era 7000-series parts (7260/7265/3160/3165/3168).
- Important symbols/configuration: API windows split between older 7260/7265 and newer 7265D/3168, NVM versions, DCCM sizing, `iwl7000_base`, high-temperature thermal throttling params, and RF configs adding HT/VHT capabilities, power backoff tables, and NVM type differences.
- Dependencies/integration: depends only on `iwl-config.h`; exported `iwl7000_mac_cfg` plus RF configs integrate into the modern MVM path.
- Risks/study notes: this is where the configuration model becomes more feature-rich: thermal policy, power backoff, host interrupt mode, LP XTAL workaround, and external NVM type all appear as table data. Those fields likely drive substantial runtime branching elsewhere.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/8000.c`
- Purpose: device-configuration table for 8000/8260/8265-class MVM hardware.
- Important symbols/configuration: API ranges 22–36, NVM version, DCCM/DCCM2/SMEM sizing, `iwl8000_base`, thermal params `iwl8000_tt_params`, shared device macro `IWL_DEVICE_8000_COMMON`, and RF configs `iwl8260_cfg` / `iwl8265_cfg`.
- Dependencies/integration: builds on `iwl-config.h` and contributes richer transport capabilities such as RX checksum offload and external NVM (`IWL_NVM_EXT`).
- Risks/study notes: `IWL_DEVICE_8260` and `IWL_DEVICE_8265` differ only in API window, so the RF structs carry most remaining feature deltas. `iwl8265_cfg` enables `vht_mu_mimo_supported`, which is an easy capability distinction to overlook.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/9000.c`
- Purpose: MAC configuration for 9000/9260/9560-class hardware.
- Important symbols/configuration: API range 30–46, SMEM sizing, firmware prefixes for 9000 and 9260 images, `iwl9000_base` with monitor/D3-debug fields and checksum offload, and multiple `iwl_mac_cfg` variants for discrete/integrated/shared-clock latency cases.
- Dependencies/integration: includes `fw/file.h` and `iwl-prph.h`, indicating firmware PHY flags and peripheral-monitoring register definitions matter at this generation.
- Risks/study notes: unlike older `cfg/*.c` files, this one does not define RF configs; it provides MAC/transport personality only. The `extra_phy_cfg_flags = FW_PHY_CFG_SHARED_CLK` variant is a key platform specialization.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/ax210.c`
- Purpose: MAC configuration for AX210-family gen2 devices.
- Important symbols/configuration: fixed API 89, very large queue capacity (`512`, `65536` max TFD queue), SMEM sizing, debug monitor register descriptors including fragmented DRAM buffer support, BA queue minima, and multiple `iwl_mac_cfg` variants (`iwl_ty_*`, `iwl_so_*`, `iwl_ma_*`) for discrete/integrated/latency/IMR combinations.
- Dependencies/integration: depends on `iwl-prph.h` and `fw/api/txq.h` for monitor and queue-size constants; these configs feed later RF+PCI matching.
- Risks/study notes: this file is transport/platform heavy and does not declare firmware names itself. The move to huge queue sizes and explicit `min_txq_size`/`min_ba_txq_size` suggests queue sizing becomes a first-class tuning parameter at HE generation.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/bz.c`
- Purpose: MAC configuration for BZ-family devices.
- Important symbols/configuration: firmware “core” max 102 encoded as API, API minimum 100, `iwl_bz_base` with EHT-era queue sizing and monitor register descriptions including DBGI SRAM FIFO pointers, and exported `iwl_bz_mac_cfg` / `iwl_gl_mac_cfg`.
- Dependencies/integration: depends on `iwl-prph.h` and `fw/api/txq.h`; `EXPORT_SYMBOL_IF_IWLWIFI_KUNIT(iwl_bz_mac_cfg)` shows test visibility is intentional.
- Risks/study notes: this file uses core-release encoding rather than simple API integers, which is a newer firmware-versioning scheme. Differences between `iwl_bz_mac_cfg` and `iwl_gl_mac_cfg` are mostly integrated/clock-latency choices.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/dr.c`
- Purpose: MAC configuration for DR-family devices.
- Important symbols/configuration: same core-release encoding style as BZ/SC, `iwl_dr_base` mirrors EHT-era transport/debug settings, `iwl_dr_mac_cfg` defines integrated gen2 behavior, and `IWL_CORE_FW()` declares the firmware image family.
- Dependencies/integration: depends on `iwl-prph.h`, `fw/api/txq.h`, and `iwl-config.h`; likely paired with separate RF config tables elsewhere.
- Risks/study notes: very similar to `bz.c`/`sc.c`, so the meaningful differences are the device-family ID and firmware prefix. This suggests a strong pattern of “shared transport base + family-specific identity”.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/rf-fm.c`
- Purpose: RF capability table and firmware declarations for FM-family/BE-era radios.
- Important symbols/configuration: `IWL_DEVICE_FM` macro sets HT/VHT/UHB/EHT capability bits, antenna topology, RBDS count, NVM type/version; exports `iwl_rf_fm` and `iwl_rf_fm_160mhz`; declares multiple firmware prefixes with `IWL_CORE_FW()`.
- Dependencies/integration: depends only on `iwl-config.h`; it is the RF-side counterpart to MAC config files like `bz.c`/`sc.c`.
- Risks/study notes: the RF table is intentionally generic, with bandwidth-limited variant layered on top. Device-name strings for BE200/BE201/BE401-class products live here, so branding and RF personality are coupled in this file.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/rf-gf.c`
- Purpose: RF capability table and firmware declarations for GF-family AX/HE/EHT-adjacent radios.
- Important symbols/configuration: API fixed at 100, firmware prefixes for SO/TY/MA/BZ/SC variants, `iwl_rf_gf` capability struct with UHB, VHT MU-MIMO, HT params, `IWL_NVM_EXT`, `IWL_NUM_RBDS_HE`, and firmware declarations via `IWL_FW_AND_PNVM` or `MODULE_FIRMWARE`.
- Dependencies/integration: pure RF-layer config consumed by MAC-family configs elsewhere; the pnvm-aware macros indicate runtime dependence on both base firmware and per-platform NVM overlays for some devices.
- Risks/study notes: mixed use of `IWL_FW_AND_PNVM` and plain `MODULE_FIRMWARE` is notable and likely reflects differing packaging requirements across silicon families. The single RF config is reused broadly, so per-platform differences must come from MAC tables or PCI matching.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/rf-hr.c`
- Purpose: RF capability table and firmware declarations for HR-family Wi-Fi 6 devices.
- Important symbols/configuration: API fixed at 100, many firmware prefixes, `IWL_DEVICE_HR` capability macro, RF variants `iwl_rf_hr1`, `iwl_rf_hr`, `iwl_rf_hr_80mhz`, and user-facing product-name strings (AX101/AX200/AX201/AX203).
- Dependencies/integration: pure RF config on top of `iwl-config.h`; paired with QU/SO/MA/BZ/SC-family MAC configs.
- Risks/study notes: `iwl_rf_hr1` differs only by `tx_with_siso_diversity`, which suggests a subtle but important RF-path distinction. There is a duplicated-looking pair `IWL_SC_A_HR_A_FW_PRE` and `IWL_SC_A_HR_B_FW_PRE` both assigned `"iwlwifi-sc-a0-hr-b0"`.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/rf-jf.c`
- Purpose: RF capability table and firmware declarations for JF-family Wi-Fi 5/early Wi-Fi 6-adjacent radios.
- Important symbols/configuration: API fixed at 77, firmware prefixes for QU/QUZ/SO, DCCM/DCCM2 sizes, thermal throttling params `iwl_jf_tt_params`, capability macro `IWL_DEVICE_JF`, and RF variants `iwl_rf_jf` / `iwl_rf_jf_80mhz`.
- Dependencies/integration: depends on `iwl-config.h`; comments note some fields are ignored when firmware offload is present, which is a runtime integration nuance.
- Risks/study notes: this table combines thermal policy and RF capability, unlike some newer RF-only files. The “ignored if not with Pu/Th MAC firmware” comment means some configuration fields are declarative but not universally effective.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/rf-pe.c`
- Purpose: placeholder branding-only file for PE-family naming.
- Important symbols/configuration: only exports user-facing adapter name strings (`BN201`, `BN203`, `BE223`, plus Killer-branded names).
- Dependencies/integration: includes `iwl-config.h` but defines no RF config object or firmware macro; comment says current `iwl_rf_wh/iwl_rf_wh_160mhz` are aliases for FM ones.
- Risks/study notes: this file is intentionally minimal; it mainly documents naming/productization status rather than behavior. Any actual RF capability for these names must come from other config objects.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/rf-wh.c`
- Purpose: supplemental RF capability definitions and branding for WH-family devices.
- Important symbols/configuration: `IWL_DEVICE_WH` macro defines non-EHT-capable Wi-Fi 7/6E-like capability shape (UHB yes, EHT not set), and `iwl_rf_wh_non_eht` is the only concrete config object here; product-name strings cover BE211/BE213/AX221 plus Killer variants.
- Dependencies/integration: depends on `iwl-config.h`; comment states the main `iwl_rf_wh`/`iwl_rf_wh_160mhz` currently alias FM configs elsewhere.
- Risks/study notes: this file exists because WH has at least one non-EHT specialization despite otherwise reusing FM-derived configs. Research should treat it as an override layer, not a full standalone RF description.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/sc.c`
- Purpose: MAC configuration for SC-family devices.
- Important symbols/configuration: core-release max 102/API min 100, `iwl_sc_base` with EHT-era queue/debug settings, `iwl_sc_mac_cfg` for integrated gen2 devices, and firmware-family declarations via `IWL_CORE_FW()` for FM/WH/SC2 variants.
- Dependencies/integration: same transport/debug dependency pattern as `bz.c` and `dr.c`; intended to combine with RF configs from `rf-fm.c`, `rf-wh.c`, or related files.
- Risks/study notes: structurally very close to `dr.c`/`bz.c`, which suggests the main role is family identification and firmware-prefix mapping. The presence of both `sc` and `sc2` firmware prefixes implies sub-revisions within the same MAC family.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/Makefile`
- Purpose: build recipe for the DVM opmode module.
- Important symbols/configuration: `iwldvm-objs` lists the DVM implementation units: bring-up, rate scaling, mac80211 hooks, ucode, TX/RX, EEPROM, calibration, thermal throttling, power, scan, RXON, and devices; optional `led.o` and `debugfs.o` are gated by `CONFIG_IWLWIFI_LEDS` and `CONFIG_IWLWIFI_DEBUGFS`.
- Dependencies/integration: `obj-$(CONFIG_IWLDVM) += iwldvm.o` makes this a separately built opmode under the shared `iwlwifi` core; `ccflags-y += -I $(src)/../` exposes parent include paths.
- Risks/study notes: this file cleanly shows DVM’s subsystem decomposition and the feature split between mandatory runtime logic and optional observability/UI pieces. For code study, it is a practical map of where legacy behavior likely lives next.
