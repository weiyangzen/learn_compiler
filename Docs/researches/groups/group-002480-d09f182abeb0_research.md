## `sources/bpf-next/drivers/net/ethernet/intel/e1000e/82571.c`

Purpose: chipset-specific support for the e1000e family covering 82571/82572/82573/82574/82583. It wires MAC/PHY/NVM ops, chooses media behavior, handles reset/init, semaphore ownership, EEPROM/flash access, SerDes state, VLAN table clearing, WoL quirks, and per-SKU capability flags.

Important symbols/configuration:
- `e1000_init_phy_params_82571`, `e1000_init_nvm_params_82571`, `e1000_init_mac_params_82571`: populate `hw->{phy,nvm,mac}` function pointers and default settings based on `hw->mac.type` and PCI device ID.
- `e1000_get_variants_82571`: final variant selection; marks quad-port adapters, disables WoL on unsupported ports, enables jumbo on `82573L`.
- Semaphore paths are split by silicon:
  - `e1000_get_hw_semaphore_82571` / `e1000_put_hw_semaphore_82571` use `SWSM`.
  - `e1000_get_hw_semaphore_82573` / `_82574` use `EXTCNF_CTRL`; 82574 adds global `swflag_mutex`.
- NVM handling:
  - `e1000_acquire_nvm_82571`, `e1000_release_nvm_82571`
  - `e1000_write_nvm_82571` dispatches to SPI or `EEWR`
  - `e1000_update_nvm_checksum_82571`, `e1000_validate_nvm_checksum_82571`, `e1000_fix_nvm_checksum_82571`
- Reset/init path:
  - `e1000_reset_hw_82571` disables PCIe master, masks interrupts, resets MAC, handles flash `EE_RST`, clears EEPROM REQ/GNT for older parts, restores LAA/SerDes state.
  - `e1000_init_hw_82571` initializes LED/VLAN/RAR/MTA/link/TXDCTL/counters.
  - `e1000_initialize_hw_bits_82571` applies many errata/workaround bit settings in `TXDCTL`, `TARC`, `CTRL[_EXT]`, `RFCTL`, `GCR/GCR2`, `PBA_ECC`.
- Link/media control:
  - `e1000_setup_link_82571`, `e1000_setup_copper_link_82571`, `e1000_setup_fiber_serdes_link_82571`
  - `e1000_check_for_serdes_link_82571` implements a four-state SerDes FSM: down, autoneg in progress, autoneg complete, forced up.
- Public chipset descriptors: `e1000_82571_info` ... `e1000_82583_info`.

Dependencies:
- Heavy use of shared driver helpers via `e1000.h`: `er32/ew32`, `e1e_rphy/e1e_wphy`, generic MAC/PHY/NVM helpers such as `e1000e_setup_link_generic`, `e1000e_read_nvm_eerd`, `e1000e_get_auto_rd_done`, `e1000e_clear_hw_cntrs_base`.
- Constants/macros come from `defines.h`, device IDs and type enums from `hw.h`, and Linux primitives like `mutex`, `usleep_range`, `msleep`.

Integration role:
- This is the per-family backend plugged into the generic driver core through `struct e1000_info` and operation tables. Probe code elsewhere can select one of the exported `e1000_*_info` objects, and the rest of the driver then calls through generic `hw->mac/phy/nvm.ops`.

Risks:
- Concurrency is delicate: different semaphores are required for different MACs, and wrong acquire/release pairing can wedge PHY/NVM access.
- Many hardcoded errata bits (`BIT(22)`, `BIT(26)`, `GCR2 |= 1`) are not self-describing here; easy to regress when refactoring.
- `global_quad_port_a` is process-global state, so behavior depends on probe ordering for quad-port tagging.
- Reset path has silicon-specific side effects around flash/autoread/LAA; changes can break persistence or manageability.
- `e1000_power_down_phy_copper_82571` returns immediately if `check_reset_block` op is absent, so power-down behavior is op-table dependent.

Study notes:
- Read this file as three layers: variant identification, op-table construction, then concrete implementations.
- The SerDes FSM and NVM/semaphore code are the most behaviorally dense areas.
- The exported `e1000_info` structs are the clearest summary of feature differences across 82571-class parts.

## `sources/bpf-next/drivers/net/ethernet/intel/e1000e/82571.h`

Purpose: small family-specific header for 82571-class definitions and public helpers.

Important symbols/configuration:
- LED defaults: `ID_LED_RESERVED_F746`, `ID_LED_DEFAULT_82573`
- 82574-specific registers/masks: `E1000_GCR_L1_ACT_WITHOUT_L0S_RX`, `E1000_EITR_82574`, `E1000_EIAC_82574`, `E1000_EIAC_MASK_82574`, `E1000_IVAR_INT_ALLOC_VALID`
- Manageability/NVM bits: `E1000_NVM_INIT_CTRL2_MNGM`
- PHY hang-detection constants: `E1000_BASE1000T_STATUS`, `E1000_IDLE_ERROR_COUNT_MASK`, `E1000_RECEIVE_ERROR_COUNTER`, `E1000_RECEIVE_ERROR_MAX`
- Public APIs declared here: `e1000_check_phy_82574`, `e1000e_get_laa_state_82571`, `e1000e_set_laa_state_82571`

Dependencies:
- Depends on broader type definitions from included driver headers; only declares interfaces, not structures.

Integration role:
- Provides the narrow set of constants and prototypes needed by the rest of the e1000e codebase for this silicon family.

Risks:
- Very small but easy to duplicate incorrectly elsewhere because some values are highly specific to 82574/82583 behavior.

Study notes:
- Use this file as an index to the truly family-unique helpers; most other constants live in `defines.h`.

## `sources/bpf-next/drivers/net/ethernet/intel/e1000e/Makefile`

Purpose: kernel build recipe for the `e1000e` driver module.

Important symbols/configuration:
- `ccflags-y += -I$(src)` and `subdir-ccflags-y += -I$(src)` force local include visibility.
- `obj-$(CONFIG_E1000E) += e1000e.o` ties build to Kconfig.
- `e1000e-y := 82571.o ich8lan.o 80003es2lan.o mac.o manage.o nvm.o phy.o param.o ethtool.o netdev.o ptp.o` defines the module object list.

Dependencies:
- Standard kbuild variables and `CONFIG_E1000E`.

Integration role:
- Shows that `82571.c` is one silicon backend inside a larger monolithic module, alongside other family backends and common logic.

Risks:
- Object ordering is usually not semantic, but missing a source file here would silently drop functionality at build time.

Study notes:
- Useful for scoping: `ethtool.c` is shared driver functionality, while `82571.c` is family-specific.

## `sources/bpf-next/drivers/net/ethernet/intel/e1000e/defines.h`

Purpose: central register-bit, mask, timeout, descriptor, PHY/NVM, and feature constants used across the driver.

Important symbols/configuration:
- Core control/status bits: `E1000_CTRL_*`, `E1000_STATUS_*`, `E1000_RCTL_*`, `E1000_TCTL_*`, `E1000_RFCTL_*`
- NVM/flash control: `E1000_EECD_*`, `E1000_NVM_*`, `NVM_*`, `NVM_SUM`
- Semaphore/ownership: `E1000_SWSM_*`, `E1000_SWSM2_LOCK`, `E1000_EXTCNF_CTRL_MDIO_SW_OWNERSHIP`
- SerDes/autoneg: `E1000_TXCW_*`, `E1000_RXCW_*`, `E1000_SCTL_*`, `AN_RETRY_COUNT`
- Interrupt definitions: `E1000_ICR_*`, `E1000_IMS_*`, `IMS_ENABLE_MASK`, `IMS_OTHER_MASK`
- PHY IDs and PHY register constants: `IGP01E1000_I_PHY_ID`, `M88E1111_I_PHY_ID`, `BME1000_E_PHY_ID_R2`, `M88E1000_*`, `GG82563_*`
- Timeouts and polling constants: `MASTER_DISABLE_TIMEOUT`, `PHY_CFG_TIMEOUT`, `MDIO_OWNERSHIP_TIMEOUT`, `AUTO_READ_DONE_TIMEOUT`, `E1000_FLASH_UPDATES`
- Error codes: `E1000_ERR_*`

Dependencies:
- Pure macro header; consumed by nearly every implementation file through `hw.h`.

Integration role:
- This is the numeric ABI between driver source and device registers. It also standardizes cross-file semantic names for NVM words, descriptor layout bits, and PHY capabilities.

Risks:
- Many fields are overloaded by hardware generation; same register family may not mean the same thing everywhere.
- Some values are literal bitfields without explanatory enums, making accidental misuse easy.
- Driver correctness depends on these constants matching silicon docs exactly.

Study notes:
- For 82571 research, focus on `SWSM`, `EECD`, `TXDCTL`, `TARC`, `RFCTL`, `GCR/GCR2`, `POEMB`, `RXCW/TXCW`, and NVM constants.

## `sources/bpf-next/drivers/net/ethernet/intel/e1000e/e1000.h`

Purpose: main Linux driver header that bridges kernel networking code with the hardware abstraction layer.

Important symbols/configuration:
- Logging helpers: `e_dbg`, `e_err`, `e_info`, `e_warn`, `e_notice`
- Descriptor count defaults and ITR bounds: `E1000_DEFAULT_{TXD,RXD}`, `E1000_{MIN,MAX}_*`, `E1000_{MIN,MAX}_ITR_USECS`
- Driver state model:
  - `enum e1000_state_t` with `__E1000_TESTING`, `__E1000_RESETTING`, `__E1000_ACCESS_SHARED_RESOURCE`, `__E1000_DOWN`
  - `FLAG_*` and `FLAG2_*` capability/workaround bits used throughout probe/runtime code
- Main OS-facing structure: `struct e1000_adapter`
  - owns rings, NAPI/work items, statistics, timestamps/PTP, wol, flags, `struct e1000_hw hw`, and netdev/pci objects
- Silicon-dispatch structure: `struct e1000_info`
- Inline hardware accessors/wrappers:
  - `e1e_rphy`, `e1e_wphy`, `e1000_read_nvm`, `e1000_write_nvm`, `e1000e_update_nvm_checksum`
  - `er32`, `ew32`, `e1e_flush`, `E1000_WRITE_REG_ARRAY`, `E1000_READ_REG_ARRAY`

Dependencies:
- Pulls in Linux kernel headers plus `hw.h`, which in turn includes lower-level hardware descriptions.

Integration role:
- This is the shared contract between generic driver code (`ethtool.c`, `netdev.c`, etc.) and silicon backends (`82571.c`).
- `struct e1000_adapter` is the driver-private anchor for virtually all higher-level behavior.

Risks:
- `struct e1000_adapter` is broad and mutable; state coupling is high.
- Flags are central but loosely typed; many feature branches rely on exact bit combinations.
- Inline register helpers make MMIO use concise but hide ordering/side-effect assumptions.

Study notes:
- For behavior tracing, follow `adapter->hw.{mac,phy,nvm}.ops` and `adapter->flags/flags2`.
- This header explains why `82571.c` can swap implementations without changing generic call sites.

## `sources/bpf-next/drivers/net/ethernet/intel/e1000e/e1000e_trace.h`

Purpose: defines a single tracepoint for e1000e-specific tracing.

Important symbols/configuration:
- `TRACE_SYSTEM e1000e_trace`
- `TRACE_EVENT(e1000e_trace_mac_register, TP_PROTO(uint32_t reg), ...)`
- Includes `trace/define_trace.h` with explicit `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE e1000e_trace`

Dependencies:
- Linux tracepoint infrastructure in `<linux/tracepoint.h>`.

Integration role:
- Enables instrumentation of a MAC register value under the `e1000e_trace` trace subsystem for module builds.

Risks:
- Only one event is visible here; usefulness depends on call sites elsewhere, which are not shown.
- Trace headers are sensitive to include/guard conventions; this one follows the kernel pattern.

Study notes:
- The event payload is minimal: just one `reg` field and a fixed print format.

## `sources/bpf-next/drivers/net/ethernet/intel/e1000e/ethtool.c`

Purpose: implements ethtool operations for configuration, diagnostics, register/EEPROM access, statistics, WoL, coalescing, EEE, timestamping, and private flags.

Important symbols/configuration:
- Stat plumbing:
  - `struct e1000_stats`
  - `e1000_gstrings_stats`, `e1000_gstrings_test`, `e1000e_priv_flags_strings`
  - `e1000_get_ethtool_stats`, `e1000_get_strings`, `e1000e_get_sset_count`
- Link settings:
  - `e1000_get_link_ksettings`, `e1000_set_link_ksettings`, `e1000_set_spd_dplx`
  - MDI/MDI-X policy is validated and only forceable with autoneg enabled.
- EEPROM/register operations:
  - `e1000_get_regs[_len]`, `e1000_get_eeprom[_len]`, `e1000_set_eeprom`
  - `set_eeprom` does byte-to-word RMW, endian conversion, and checksum update for checksum-covered regions or flash-backed parts.
- Ring sizing:
  - `e1000_get_ringparam`, `e1000_set_ringparam`
  - Resizes are serialized with `__E1000_RESETTING`; active interfaces allocate temporary rings first to avoid breaking MSI-X ISR ring pointers.
- Diagnostics:
  - `e1000_reg_test`, `e1000_eeprom_test`, `e1000_intr_test`, `e1000_loopback_test`, `e1000_link_test`, `e1000_diag_test`
  - Loopback path includes descriptor ring allocation, PHY/fiber/SerDes loopback setup, frame pattern generation/checking, cleanup.
- Power/feature ops:
  - `e1000_get_wol`, `e1000_set_wol`
  - `e1000_get_coalesce`, `e1000_set_coalesce`
  - `e1000e_get_eee`, `e1000e_set_eee`
  - `e1000e_get_ts_info`
  - `e1000e_get_priv_flags`, `e1000e_set_priv_flags`
- Registration: `static const struct ethtool_ops e1000_ethtool_ops`, exported via `e1000e_set_ethtool_ops`.

Dependencies:
- Uses Linux ethtool/netdevice/IRQ/PM/DMA APIs.
- Calls deep driver internals from `e1000.h`: reset/up/down, NVM/PHY access, timestamp/PTP, RSS config, and many hardware helpers.

Integration role:
- This is the admin/control-plane surface for the driver. It converts user-space ethtool requests into driver state changes and low-level hardware transactions.

Risks:
- Many operations directly manipulate live hardware and rely on reset serialization with a single bit flag; missing lock discipline would be costly.
- Offline diagnostics temporarily reconfigure device state and can be disruptive.
- EEPROM writes are checksum-sensitive and differ by NVM type.
- Several test routines use direct register expectations keyed by MAC type; these are fragile across silicon variations.
- Loopback setup is especially hardware-specific and includes magic PHY writes.

Study notes:
- The reset-serialization pattern around `__E1000_RESETTING` is reused in multiple setters.
- `e1000_diag_test` is the highest-level orchestration entry point.
- For 82571-family research, cross-reference loopback branches for `e1000_82571`, `e1000_82572`, `e1000_82574`, and `e1000_phy_bm`.

## `sources/bpf-next/drivers/net/ethernet/intel/e1000e/hw.h`

Purpose: low-level hardware model for the e1000e driver: device IDs, silicon/media/PHY enums, descriptor formats, statistics structures, operation tables, and the `e1000_hw` object graph.

Important symbols/configuration:
- Device IDs for all supported parts, including 82571-class constants like `E1000_DEV_ID_82571EB_*`, `E1000_DEV_ID_82574L`, `E1000_DEV_ID_82583V`
- Core enums:
  - `enum e1000_mac_type`, `enum e1000_media_type`, `enum e1000_nvm_type`, `enum e1000_phy_type`, `enum e1000_fc_mode`, `enum e1000_serdes_link_state`
- Descriptor and stats layouts:
  - `union e1000_rx_desc_extended`, `union e1000_rx_desc_packet_split`
  - `struct e1000_tx_desc`, `struct e1000_context_desc`, `struct e1000_data_desc`
  - `struct e1000_hw_stats`, `struct e1000_phy_stats`
- Op-table interfaces:
  - `struct e1000_mac_operations`
  - `struct e1000_phy_operations`
  - `struct e1000_nvm_operations`
- Hardware state containers:
  - `struct e1000_mac_info`, `struct e1000_phy_info`, `struct e1000_nvm_info`, `struct e1000_fc_info`
  - family-specific `dev_spec` unions including `struct e1000_dev_spec_82571 { bool laa_is_present; u32 smb_counter; }`
  - top-level `struct e1000_hw`

Dependencies:
- Includes `regs.h` and `defines.h`, then later `mac.h`, `phy.h`, `nvm.h`, `manage.h`, and finally family headers like `82571.h`.

Integration role:
- This header defines the abstraction boundary used by both generic code and family backends. `82571.c` fills the op tables and per-device fields declared here.

Risks:
- Hardware behavior is expressed through function pointers plus mutable state; incorrect op table selection can mis-drive the device.
- `dev_spec` is a tagged union without type safety beyond `mac.type`.
- Descriptor struct layout is ABI-critical for DMA.

Study notes:
- Treat `struct e1000_hw` as the hardware-centric half of `struct e1000_adapter`.
- The op tables here explain why the rest of the driver can stay largely silicon-agnostic.
- `dev_spec.e82571` is the key 82571-only extension used for LAA tracking and SMBI timeout behavior.
