## `sources/bpf-next/drivers/staging/rtl8723bs/hal/rtl8723b_hal_init.c`
- Purpose: main 8723B HAL control plane for firmware download/reset, efuse reads/parsing, chip-version detection, beacon setup, rate-mask updates, Tx descriptor construction, and `SetHwReg8723B`/`GetHwReg8723B` dispatch.
- Important symbols: `_FWDownloadEnable`, `_WriteFW`, `polling_fwdl_chksum`, `_FWFreeToGo`, `rtl8723b_FirmwareDownload`, `Hal_ReadEFuse`, `ReadChipVersion8723B`, `rtl8723b_update_txdesc`, `rtl8723b_fill_fake_txdesc`, `SetHwReg8723B`, `GetHwReg8723B`, `GetHalDefVar8723B`.
- Dependencies/integration: heavy user of `rtw_read/write{8,16,32}`, firmware loader API, efuse helpers, ODM rate selection, BT coexist hooks, H2C firmware commands, and register/mask constants from the HAL headers. This is the bridge between core MAC/PHY state and SDIO-specific init/xmit paths.
- Risks/study notes: `_BlockWrite` has an apparently incomplete “phase 2” path that computes 8-byte block counts but never writes them; `pBTFirmware` is allocated but unused; many flows rely on magic register values and polling loops; `hw_var_set_correct_tsf` uses `do_div` on `pmlmeext->TSFValue`, which mutates the dividend; `rtl8723b_cal_txdesc_chksum` ORs 16-bit words rather than using a more obvious additive checksum, so descriptor checksum semantics should be verified against hardware docs.

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/rtl8723b_phycfg.c`
- Purpose: BB/RF register access layer plus MAC/BB/RF configuration sequencing, Tx power index programming, and channel/bandwidth switching logic.
- Important symbols: `PHY_QueryBBReg_8723B`, `PHY_SetBBReg_8723B`, `PHY_QueryRFReg_8723B`, `PHY_SetRFReg_8723B`, `PHY_MACConfig8723B`, `PHY_BBConfig8723B`, `PHY_RFConfig8723B`, `PHY_SetTxPowerLevel8723B`, `PHY_SetSwChnlBWMode8723B`.
- Dependencies/integration: depends on register definitions from `Hal8192CPhyReg.h`, shared HAL state in `hal_com_data`, and ODM header-driven configuration entry points such as `ODM_ConfigBBWithHeaderFile` and `ODM_ConfigRFWithHeaderFile`.
- Risks/study notes: RF serial access is synchronous and delay-heavy; several helpers still touch both RF paths even though RF6052 init later sets `NumTotalRFPath = 1`; `PHY_HandleSwChnlAndSetBW8723B` updates global channel/BW state before doing the hardware change and manually rolls back only on stop/remove paths.

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/rtl8723b_rf6052.c`
- Purpose: RF6052-specific configuration, especially bandwidth programming and RF header-file loading.
- Important symbols: `PHY_RF6052SetBandwidth8723B`, `PHY_RF6052_Config8723B`, `phy_RF6052_Config_ParaFile`.
- Dependencies/integration: consumes `PHY_SetRFReg`/`PHY_SetBBReg`, `bb_register_def`, and ODM RF/Tx-power-tracking config loaders. `PHY_RFConfig8723B` in `rtl8723b_phycfg.c` wraps this file.
- Risks/study notes: `pHalData->NumTotalRFPath` is hard-set to `1`, but the bandwidth setter still writes RF path B too; this file assumes ODM header tables fully define the RF state, so most chip behavior is effectively data-driven and not visible here.

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/rtl8723b_rxdesc.c`
- Purpose: post-Rx PHY-stat accounting for UI-style RSSI and link-quality averages.
- Important symbols: `rtl8723b_process_phy_info`, `process_rssi`, `process_link_qual`.
- Dependencies/integration: called from the SDIO receive path after ODM parses PHY status into `recv_frame` attributes.
- Risks/study notes: the averaging accumulators grow monotonically until `update_req` resets them, so long runtimes could overflow `total_num`/`total_val` depending on their underlying types.

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/rtl8723bs_recv.c`
- Purpose: SDIO receive-side software pipeline: initialize recv buffers, parse Rx descriptors, allocate/copy SKBs, attach PHY info, dispatch normal frames, and route C2H packets.
- Important symbols: `update_recvframe_attrib`, `update_recvframe_phyinfo`, `rtl8723bs_recv_tasklet`, `rtl8723bs_c2h_packet_handler`, `rtl8723bs_init_recv_priv`, `rtl8723bs_free_recv_priv`.
- Dependencies/integration: fed by `sdio_ops.c` via queued `recv_buf`s; uses ODM PHY parsing, station lookup, MLME state, and `rtl8723b_process_phy_info`.
- Risks/study notes: `pattrib->shift_sz` is consumed in offset calculations but is never populated in the visible descriptor parser; malformed packets break out and effectively drop the rest of the current recv buffer; the tasklet performs frequent `GFP_ATOMIC` allocations and full packet copies, which is simple but costly.

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/rtl8723bs_xmit.c`
- Purpose: SDIO transmit-side scheduling and aggregation: queue `xmit_frame`s, pack them into `xmit_buf`s, enforce FIFO/OQT space, and write them to SDIO ports.
- Important symbols: `rtw_sdio_wait_enough_TxOQT_space`, `rtl8723_dequeue_writeport`, `xmit_xmitframes`, `rtl8723bs_xmit_buf_handler`, `rtl8723bs_xmit_thread`, `rtl8723bs_mgnt_xmit`, `rtl8723bs_hal_xmit`.
- Dependencies/integration: relies on HAL FIFO/OQT status queries, `rtl8723b_update_txdesc`, the SDIO write-port op, and xmit queue management from the core driver.
- Risks/study notes: aggregation and coalescing run in large critical sections; error handling around first-frame coalesce failure leaves subtle `priv_data` ownership paths; return values are non-obvious (`rtl8723_dequeue_writeport` returns “queue empty” truthiness, not status); management beacons bypass the pending queue and write directly.

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/sdio_halinit.c`
- Purpose: SDIO-specific power-on/power-off, full hardware init/deinit sequencing, queue/page layout, interrupt setup, efuse parsing, and SDIO-specific `SetHwReg`/`GetHwReg` wrappers.
- Important symbols: `CardEnable`, `_InitPowerOn_8723BS`, `_InitQueueReservedPage`, `rtl8723bs_hal_init`, `rtl8723bs_hal_deinit`, `ReadAdapterInfo8723BS`, `SetHwReg8723BS`, `GetHwReg8723BS`.
- Dependencies/integration: orchestrates firmware download, MAC/BB/RF config, LLT init, IQK/LCK, BT coexist setup, and SDIO interrupt/page bookkeeping. It is the main entry point for bringing the device up.
- Risks/study notes: side effects are broad even in info-read paths (`_ReadAdapterInfo8723BS` may power on/off the card); heavy use of hard-coded register values and blocking polls; `SetHwReg8723BS` has a visible no-op `HW_VAR_RXDMA_AGG_PG_TH` case that reads the value but does not program hardware.

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/sdio_ops.c`
- Purpose: low-level SDIO bus ops, address translation, aligned read/write helpers, local-register helpers, interrupt handling, Rx FIFO draining, and Tx free-page/OQT queries.
- Important symbols: `_cvrt2ftaddr`, `sdio_read{8,16,32,N}`, `sdio_write{8,16,32,N}`, `sdio_read_port`, `sdio_write_port`, `sd_int_hdl`, `sd_int_dpc`, `sd_recv_rxfifo`, `HalQueryTxBufferStatus8723BSdio`, `HalQueryTxOQTBufferStatus8723BSdio`.
- Dependencies/integration: plugs into the adapter I/O vtable via `sdio_set_intf_ops`; uses SDIO CMD52/CMD53 helpers, local interrupt registers, and hands completed Rx buffers to `rtl8723bs_recv_tasklet`.
- Risks/study notes: multiple paths fall back to CMD52 when MAC power is off or firmware is in PS mode; unaligned access is handled by bounce buffers; `sd_recv_rxfifo` can lose ownership of a dequeued `recv_buf` on read failure; interrupt DPC reads free-page registers but does not itself update the cached page counters.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/Hal8192CPhyReg.h`
- Purpose: BB/RF register map and bitmask catalog used by PHY/RF code.
- Important symbols: page-8/page-9/page-A/page-C/page-D/page-E register offsets, `RF_CHNLBW`, `bLSSIReadAddress`, `bLSSIReadBackData`, `bMaskByte*`, `bMaskDWord`, `bCCKSideBand`.
- Dependencies/integration: consumed directly by `rtl8723b_phycfg.c` and `rtl8723b_rf6052.c`.
- Risks/study notes: the file is legacy-named for 8192C but clearly reused for 8723B; comments are partly stale, so code meaning should be trusted more than header prose.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/HalPwrSeqCmd.h`
- Purpose: defines the small power-sequence command DSL used by `HalPwrSeqCmdParsing`.
- Important symbols: `PWR_CMD_*`, `PWR_BASEADDR_*`, interface/fab/cut masks, `struct wlan_pwr_cfg`, `HalPwrSeqCmdParsing`.
- Dependencies/integration: `sdio_halinit.c` uses this API to execute `rtl8723B_card_enable_flow`, `rtl8723B_enter_lps_flow`, and `rtl8723B_card_disable_flow`.
- Risks/study notes: the command struct uses C bitfields for several packed nibbles, so layout is compiler-defined; that is usually acceptable inside the kernel build but is still ABI-sensitive.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/HalVerDef.h`
- Purpose: defines chip/version/vendor enums plus helper macros for inspecting `struct hal_version`.
- Important symbols: `enum hal_ic_type_e`, `enum hal_chip_type_e`, `enum hal_cut_version_e`, `enum hal_vendor_e`, `struct hal_version`, `IS_NORMAL_CHIP`, `IS_CHIP_VENDOR_*`.
- Dependencies/integration: `ReadChipVersion8723B` fills this structure and many runtime decisions inspect it.
- Risks/study notes: macros depend on `ROM_VERSION_MASK`, which is not defined here and must come from another included header.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/basic_types.h`
- Purpose: base types, endian-conversion macros, bitfield extraction/insertion helpers, flag helpers, and alignment macros.
- Important symbols: `EF*BYTE`, `LE_BITS_TO_*`, `SET_BITS_TO_LE_*`, `N_BYTE_ALIGMENT`, `TEST_FLAG`/`SET_FLAG`.
- Dependencies/integration: pervasive infrastructure for descriptor parsing and register/packet bitfield access across the driver.
- Risks/study notes: setter macros write through raw typed pointers and assume the pointed storage is writable and suitably aligned; `N_BYTE_ALIGMENT` is widely reused for manual buffer alignment.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/cmd_osdep.h`
- Purpose: OS-dependent command/event queue function declarations.
- Important symbols: `rtw_init_cmd_priv`, `rtw_init_evt_priv`, `_rtw_enqueue_cmd`, `_rtw_dequeue_cmd`.
- Dependencies/integration: included by `drv_types.h`, so it is part of the top-level type/entry-point surface for command and event subsystems.
- Risks/study notes: header is declaration-only; behavior must be studied elsewhere.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/drv_types.h`
- Purpose: central umbrella header that assembles the driver’s type system and declares `registry_priv`, `dvobj_priv`, `adapter`, and key helper macros.
- Important symbols: `struct registry_priv`, `struct dvobj_priv`, `struct adapter`, `RTW_CANNOT_{IO,RX,TX}`, `GET_PRIMARY_ADAPTER`, `adapter_to_dvobj`, `adapter_to_pwrctl`.
- Dependencies/integration: almost every HAL/C core file includes this; it wires together MLME, xmit/recv, power control, SDIO data, and netdev-facing state.
- Risks/study notes: very high coupling and compile-time fan-in; global adapter state mixes hardware, threading, netdev, and policy fields, making lifecycle ordering critical.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/drv_types_sdio.h`
- Purpose: SDIO-specific per-interface data container.
- Important symbols: `struct sdio_data` with `func_number`, block-mode flags, transfer length, `sdio_func *func`, and IRQ thread pointer.
- Dependencies/integration: embedded in `dvobj_priv` and used throughout `sdio_ops.c`/`sdio_halinit.c`.
- Risks/study notes: minimal wrapper; block sizing here directly shapes port-read/write rounding behavior.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/hal_btcoex.h`
- Purpose: public BT coexistence API and small local coexistence state struct.
- Important symbols: `struct bt_coexist`, notification hooks like `hal_btcoex_ScanNotify`, `hal_btcoex_ConnectNotify`, `hal_btcoex_IQKNotify`, and policy queries like `hal_btcoex_GetRaMask`.
- Dependencies/integration: many HAL init/power/rate-control paths call into this API, so coexistence is a first-class policy dependency.
- Risks/study notes: implementation is external to this prompt, so many behavior decisions in the visible code are effectively delegated to an unseen subsystem.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/hal_com.h`
- Purpose: common HAL definitions and exported helper prototypes shared across chip/interface code.
- Important symbols: descriptor rate constants, `MAX_DLFW_PAGE_SIZE`, Tx queue select bits, channel-plan helpers, C2H helpers, `SetHwReg`/`GetHwReg`, `GetHalDefVar`.
- Dependencies/integration: included by higher HAL code and exposes the cross-file API contract that SDIO/chip-specific files build on.
- Risks/study notes: mixes constants, helper prototypes, and generic HAL operations in one surface; many seemingly simple operations are actually delegated into common code not shown here.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/hal_com_h2c.h`
- Purpose: small H2C ABI header for fixed command lengths and reserved-page location payload structure.
- Important symbols: `H2C_*_LEN` constants and `struct rsvdpage_loc`.
- Dependencies/integration: firmware-power/media/rate-control command builders in HAL code rely on these lengths to match firmware expectations.
- Risks/study notes: these constants are firmware ABI, so any mismatch with actual firmware layout would break command parsing.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/hal_com_phycfg.h`
- Purpose: PHY/Tx-power shared definitions and function prototypes.
- Important symbols: `enum rate_section`, `struct bb_register_def`, Tx-power-by-rate/limit APIs, `PHY_GetTxPowerTrackingOffset`, `Hal_ChannelPlanToRegulation`.
- Dependencies/integration: used by PHY/RF config and by power-limit logic in `rtl8723b_phycfg.c`.
- Risks/study notes: this header exposes the dense Tx-power table model; most rate/power behavior is table-driven, so correctness depends on consistent dimensions and matching header-file data loaders.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/hal_com_reg.h`
- Purpose: common MAC/SDIO register map plus bit definitions, queue/page macros, interrupt bits, and receive/transmit control masks.
- Important symbols: `REG_*` addresses, `RCR_*`, `TX_SELE_*`, `SDIO_REG_*`, `SDIO_HISR_*`, `MASK_SDIO_HISR_CLEAR`, `RF_*`/power/control bits.
- Dependencies/integration: foundational for almost every visible source file; all register programming is expressed through these macros.
- Risks/study notes: very broad header with mixed MAC, PHY-adjacent, and SDIO-local definitions; naming reflects historical 8192C/8723 reuse, so semantic drift is possible.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/hal_data.h`
- Purpose: defines the main per-adapter HAL state (`struct hal_com_data`) plus DM, RF-path, Tx-power, SDIO FIFO, coexistence, and register-cache state.
- Important symbols: `struct dm_priv`, `struct hal_com_data`, `GET_HAL_DATA`, fields like `VersionID`, firmware versions, channel/BW state, power tables, `PHYRegDef`, `RfRegChnlVal`, SDIO free-page/OQT counters, and `odmpriv`.
- Dependencies/integration: all chip/interface-specific code reads or mutates this structure; it is the shared state backbone between init, PHY, xmit/recv, power, and BT coexistence code.
- Risks/study notes: the structure is monolithic and highly stateful, with many cached hardware values and configuration tables; subtle init-order bugs are plausible because fields from many subsystems are populated incrementally across different files.
