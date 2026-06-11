## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/sw.c`
- Purpose: software-side bring-up for the RTL8192EE PCIe device; wires the chip into `rtlwifi` via `rtl_hal_ops`, `rtl_hal_cfg`, PCI IDs, PM ops, and module parameters.
- Important symbols/configuration: `rtl92ee_init_sw_vars()` seeds RX/TX config, IRQ masks, power-save defaults, ASPM policy, band/mode (`2.4G`, single MAC/PHY), allocates `rtlhal.pfirmware`, and asynchronously requests `rtlwifi/rtl8192eefw.bin`. `rtl92ee_init_aspm_vars()` hard-codes several ASPM/D3 defaults and gates support through `mod_params->aspm_support`.
- Dependencies: heavy dependence on shared `rtlwifi` core/PCl/mac80211 glue (`rtl_priv`, `rtl_pci`, `rtl_fw_cb`, BT coexist ops, register macros from `reg.h`/`def.h`).
- Integration role: this is the main registration unit for 8192EE; other files supply the function bodies referenced by `rtl8192ee_hal_ops` and the constant tables used during PHY/RF init.
- Risks: firmware request is async, so later init paths must tolerate firmware not being ready immediately; many defaults are literal constants with chipset-specific assumptions; `rtl92ee_get_btc_status()` always returns `true`, so coexistence capability is effectively unconditional in this view.
- Study notes: the `rtl92ee_hal_cfg.maps[]` table is the cross-chip abstraction layer; understanding it explains how generic `rtlwifi` code reaches chip-specific registers and interrupt bits.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/table.c`
- Purpose: ships raw initialization tables for RTL8192EE MAC/PHY/RF/AGC programming.
- Important symbols/configuration: `RTL8192EE_PHY_REG_ARRAY`, `_PG`, `RADIOA`, `RADIOB`, `MAC_ARRAY`, `AGC_TAB_ARRAY`. The values are register/value streams, with embedded sentinel pairs like `0xFF010718, 0xABCD` and `0xCDCDCDCD, 0xCDCD`.
- Dependencies: consumed by table-driven setup code elsewhere (`phy.c`/RF init paths not shown here); relies on `table.h` for exported names/lengths.
- Integration role: these arrays are effectively binary hardware configuration blobs compiled into the driver.
- Risks: meaning of the sentinel entries is not self-describing here, so callers must parse them correctly; editing values is high-risk because there is no local validation or schema.
- Study notes: the `_PG` table looks like per-path/per-group power tuning data rather than plain register init; treat these arrays as firmware-adjacent hardware tuning data, not normal logic.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/table.h`
- Purpose: exports the RTL8192EE table symbols and their expected element counts.
- Important symbols/configuration: `*_LEN` macros for each array and `extern u32 ...[]` declarations.
- Dependencies: `linux/types.h` only; consumers in PHY/RF init code depend on these lengths matching the compiled arrays.
- Integration role: ABI boundary between generated/static table data and the code that iterates it.
- Risks: the lengths are manual constants, so array edits in `table.c` can silently desynchronize from header metadata.
- Study notes: counts are element counts, not byte sizes; callers need to iterate in the proper stride for each table format.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/trx.c`
- Purpose: TX/RX datapath logic for RTL8192EE, including descriptor programming, RX descriptor decode, PHY status translation, DMA ring accounting, and early mode support.
- Important symbols/configuration: `_rtl92ee_map_hwqueue_to_fwqueue()`, `rtl92ee_rx_query_desc()`, `rtl92ee_tx_fill_desc()`, `rtl92ee_tx_fill_cmddesc()`, descriptor-ring helpers (`rtl92ee_get_available_desc`, `rtl92ee_is_tx_desc_closed`, `rtl92ee_set_desc`, `rtl92ee_get_desc`).
- Dependencies: shared `rtlwifi` stats/mac80211 helpers, descriptor accessors from `trx.h`, register constants from `reg.h`/`def.h`, DMA API, and PCI ring state in `rtl_pci`.
- Integration role: translates mac80211 SKBs and received buffers into the chip’s on-wire/on-DMA descriptor format; this is the critical boundary between generic networking code and hardware queues.
- Risks: DMA mapping happens here but unmapping is elsewhere and must stay consistent; `rtl92ee_tx_polling()` is empty, so explicit polling requests are effectively ignored in this file; RX status fields like `is_ht`/`rx_is40mhzpacket` are consumed here but not populated visibly in this function, so correct behavior depends on prior filling not shown.
- Study notes: `_rtl92ee_query_rxphystatus()` contains the chip-specific RSSI/EVM math; `_rtl92ee_insert_emcontent()` documents how “early mode” aggregates length metadata into an 8-byte header.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/trx.h`
- Purpose: descriptor layout contract for RTL8192EE TX/RX and helper accessors for manipulating little-endian descriptor words.
- Important symbols/configuration: size constants (`TX_DESC_SIZE`, `RX_DESC_SIZE`, `MAX_RECEIVE_BUFFER_SIZE`), many `set_*`/`get_*` helpers, packed structs `phy_status_rpt`, `rx_fwinfo`, `tx_desc`, `rx_desc`, and `RTL92EE_RX_HAL_IS_CCK_RATE`.
- Dependencies: generic bit helpers like `le32p_replace_bits`, `le32_get_bits`, `GENMASK`, `BIT`; consumed heavily by `trx.c` and ring-management code.
- Integration role: low-level hardware ABI for both host descriptors and PHY report interpretation.
- Risks: the file hardcodes `IS_LITTLE_ENDIAN 1`, so the packed bitfield structs are only meaningful under that assumption; comments and offsets are partly inconsistent with actual writes (for example “Dword 11” comments vs pointer arithmetic), so the inline helpers are the real source of truth.
- Study notes: use the accessor helpers, not the packed C bitfield structs, when tracing actual descriptor programming; the bitfield structs are documentation-like and compiler-layout-sensitive.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/Makefile`
- Purpose: builds the `rtl8192se` module from its object list when `CONFIG_RTL8192SE` is enabled.
- Important symbols/configuration: `rtl8192se-objs := dm.o fw.o hw.o led.o phy.o rf.o sw.o table.o trx.o`.
- Dependencies: Kbuild only.
- Integration role: declares the compilation unit boundary for the SE chipset driver.
- Risks: object list is manual; missing or stale entries would silently change what functionality gets linked.
- Study notes: this confirms the SE driver mirrors the same major split as EE: `sw`, `hw`, `phy`, `trx`, `fw`, `dm`, `led`, tables.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/def.h`
- Purpose: chip-local constants, firmware-command enums, and descriptor helper macros/structs for RTL8192SE.
- Important symbols/configuration: queue selectors (`QSLT_*`), descriptor sizes, TX/RX descriptor accessors, RF/firmware enums (`rf_optype`, `fwcmd_iotype`), and PHY-status structs `rx_fwinfo`, `phy_sts_cck_8192s_t`.
- Dependencies: shared rate macros and kernel bit helpers; consumed by `hw.c`, `fw.c`, `trx.c`, `phy.c`, `dm.c`.
- Integration role: central SE-specific hardware contract layer.
- Risks: descriptor programming relies on exact bit semantics; `CLEAR_PCI_TX_DESC_CONTENT` preserves the next-descriptor field by design, so callers must understand chained-descriptor behavior before zeroing.
- Study notes: `fwcmd_iotype` is the key vocabulary shared between dynamic-management code and PHY/firmware command dispatch.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/dm.c`
- Purpose: dynamic management loop for EDCA turbo, tx-power tracking, rate adaptation, DIG/initial gain, false-alarm accounting, MRC switching, and dynamic TX power.
- Important symbols/configuration: `_rtl92s_dm_check_edca_turbo()`, `_rtl92s_dm_refresh_rateadaptive_mask()`, `_rtl92s_dm_switch_baseband_mrc()`, `_rtl92s_dm_dynamic_txpower()`, DIG initialization and watchdog path `rtl92s_dm_watchdog()`.
- Dependencies: register I/O, PHY/FW command helpers, firmware-version checks, statistics in `rtlpriv->stats`, and many fields under `rtlpriv->dm`/`ra`.
- Integration role: periodic policy layer that adjusts hardware/runtime settings after basic init.
- Risks: many thresholds are magic constants and branch on RF type/firmware version; some logic is visibly coarse or duplicated, e.g. `_rtl92s_dm_init_rate_adaptive_mask()` computes `useramask` then immediately forces it to `false`, which effectively disables that feature in this file.
- Study notes: start with `rtl92s_dm_init()` and `rtl92s_dm_watchdog()`; the rest are pluggable sub-policies keyed off shared state in `rtl_priv`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/dm.h`
- Purpose: exports DM enums, thresholds, and init/watchdog entry points.
- Important symbols/configuration: DIG algorithm/state enums, RATR state enum, TX power level/threshold macros, and prototypes for `rtl92s_dm_init*` and `rtl92s_dm_watchdog`.
- Dependencies: consumed by `dm.c`, `hw.c`, `phy.c`.
- Integration role: compact public interface for the SE dynamic-management subsystem.
- Risks: duplicated naming around TX power levels (`TX_HIGH_PWR_LEVEL_*` and `TX_HIGHPWR_LEVEL_*`) can be confusing when reading call sites.
- Study notes: this header is small but useful for decoding state-machine values observed in `dm.c`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/fw.c`
- Purpose: firmware loader and host-to-controller command transport for RTL8192SE.
- Important symbols/configuration: staged download path in `rtl92s_download_fw()` (`IMEM` -> `EMEM` -> `DMEM`), `_rtl92s_firmware_enable_cpu()`, `_rtl92s_firmware_checkready()`, H2C builders `_rtl92s_fill_h2c_cmd()`/`_rtl92s_firmware_set_h2c_cmd()`, and exported power/join-bss commands.
- Dependencies: `fw.h` header layouts, TX command queue/rings, `fill_tx_cmddesc`, chip registers like `TCR`, `RQPN`, `WFM*`.
- Integration role: bridges firmware image bytes and structured runtime commands into the device’s command queue.
- Risks: firmware parsing assumes header sizes and buffer bounds are correct; H2C packing code manually manages alignment and continuation bits; download success depends on tight polling loops and exact register state transitions.
- Study notes: the loader uses SKBs and normal TX machinery even for firmware fragments, so TXCMD queue behavior matters during bring-up as much as during runtime H2C traffic.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/fw.h`
- Purpose: firmware ABI definitions for the SE chipset.
- Important symbols/configuration: firmware buffer sizes, `fw_priv`, `fw_hdr`, `rt_firmware`, H2C payload structs, H2C command enums, and the `FW_CMD_IO_*` macros for the register-backed firmware command map.
- Dependencies: consumed by `fw.c`, `phy.c`, and DM code using firmware commands.
- Integration role: formalizes the in-memory firmware image format and the runtime H2C/control protocol.
- Risks: many structures are layout-sensitive and implicitly wire-format-facing; size constants are large fixed buffers, so misuse has high memory and safety impact.
- Study notes: `fw_priv` is embedded inside the firmware header and patched before DMEM download; that is the main customization hook visible here.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/hw.c`
- Purpose: main hardware control plane for RTL8192SE: init, shutdown, register get/set dispatch, EEPROM parsing, interrupt control, media-state programming, key programming, rate-table updates, suspend/resume, and RF-kill handling.
- Important symbols/configuration: `rtl92se_hw_init()`, `_rtl92se_macconfig_before_fwdownload()`, `_rtl92se_macconfig_after_fwdownload()`, `rtl92se_set_hw_reg()`, `_rtl92se_read_adapter_info()`, `rtl92se_set_key()`, `rtl92se_gpio_radio_on_off_checking()`.
- Dependencies: almost every subsystem: EFUSE, CAM, PS, PHY, FW, LED, PCI rings, mac80211 state, and SE register macros.
- Integration role: orchestrator for the entire device lifecycle; most other SE files plug into function pointers consumed here or called from here.
- Risks: extensive register programming uses magic values and timing-sensitive delays; several `HW_VAR_*` cases are stubs/no-ops, so unsupported control paths can silently do nothing; EEPROM parsing writes many power tables directly into runtime state with minimal validation.
- Study notes: read `rtl92se_hw_init()` top-down first, then map helper calls; it shows the real init order: MAC pre-FW -> firmware -> MAC post-FW -> MAC/BB/RF tables -> txpower -> security -> DM.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/hw.h`
- Purpose: exports SE hardware-control entry points and a few link/network constants.
- Important symbols/configuration: `MSR_LINK_*`, `WIRELESS_11*`, and prototypes for hw init/control functions.
- Dependencies: used by the rest of the SE driver and by generic `rtlwifi` glue through ops tables.
- Integration role: public surface for the SE hardware backend.
- Risks: minimal on its own; correctness depends on callers matching the no-op/stub behavior of some implementations in `hw.c`.
- Study notes: useful as an index of what the SE backend exposes, especially for rate, beacon, key, and power-state operations.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/led.c`
- Purpose: software LED control for the SE chipset.
- Important symbols/configuration: `rtl92se_sw_led_on()`, `rtl92se_sw_led_off()`, `_rtl92se_sw_led_control()`, `rtl92se_led_control()`, all operating on `LEDCFG`.
- Dependencies: `rtl_priv`, PCI/shared power-save state, LED pin enums from shared headers.
- Integration role: small user-visible status layer invoked from init, link-state changes, and power transitions.
- Risks: `rtl92se_sw_led_off()` returns early when `rtlpriv->max_fw_size` is nonzero, which means LED-off logic is skipped in the normal “firmware present” case visible here; that condition stands out as suspicious compared with other files.
- Study notes: behavior is mostly “LED0 on for power/link, off for power-off”; there is little blink/state richness in this implementation.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/led.h`
- Purpose: LED control prototypes for the SE driver.
- Important symbols/configuration: declarations for `rtl92se_sw_led_on`, `rtl92se_sw_led_off`, `rtl92se_led_control`.
- Dependencies: shared LED enums/types from included headers at call sites.
- Integration role: tiny interface layer.
- Risks: none beyond matching the behavior quirks in `led.c`.
- Study notes: effectively just the public index for the LED module.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/phy.c`
- Purpose: baseband/RF programming, bandwidth/channel switching, tx-power programming, firmware-command dispatch, and RF power-state transitions for RTL8192SE.
- Important symbols/configuration: BB/RF register accessors, `rtl92s_phy_bb_config()`, `rtl92s_phy_rf_config()`, `rtl92s_phy_sw_chnl()`, `rtl92s_phy_set_bw_mode()`, `rtl92s_phy_set_txpower()`, `rtl92s_phy_set_fw_cmd()`, and the large internal register-definition/bootstrap helpers.
- Dependencies: SE table data, RF6052 helpers, firmware command protocol, BB/RF register constants, PS state, and shared `rtl_priv->phy`.
- Integration role: turns static tables plus runtime policy into actual MAC/BB/RF register writes; this is the deepest hardware programming layer in the visible code.
- Risks: very timing- and sequence-sensitive; many paths depend on firmware version, RF type, and exact path maps; firmware-command handling mixes direct register pokes with register-mapped “command IO” semantics, increasing statefulness.
- Study notes: split the file mentally into five areas: raw BB/RF access, bandwidth/channel switching, BB/RF/table config, tx-power logic, and firmware-command orchestration. `rtl92s_phy_set_fw_cmd()` is the key bridge from DM policy to hardware/firmware action.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/phy.h`
- Purpose: public PHY/RF interface and constants for RTL8192SE.
- Important symbols/configuration: RF/path counts, channel-switch command table sizes, `version_8192s`, `swchnlcmd_id`, `baseband_config_type`, `hal_get_firmwareversion()`, and PHY/RF API prototypes.
- Dependencies: consumed by `phy.c`, `hw.c`, `dm.c`, and RF code not shown.
- Integration role: type/constant boundary for the SE PHY subsystem.
- Risks: `hal_get_firmwareversion()` blindly casts `rtlhal.pfirmware` to `struct rt_firmware *`, so callers must ensure firmware memory is initialized.
- Study notes: this header is the map for `phy.c`; the enum and macro names make the control-flow in that large file much easier to follow.
