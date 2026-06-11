## `sources/bpf-next/drivers/staging/rtl8723bs/include/wlan_bssdef.h`
- Purpose: central 802.11 data-model header for the RTL8723BS driver; defines SSID, PHY/BSS metadata, encryption/auth enums, and the packed `wlan_bssid_ex` scan/join record carried through cfg80211/MLME paths.
- Important symbols: `MAX_IE_SZ`, `struct ndis_802_11_ssid`, `struct ndis_802_11_conf`, `struct wlan_phy_info`, `struct wlan_bcn_info`, `struct wlan_bssid_ex`, `get_wlan_bssid_ex_sz()`, `struct wlan_network`, power/VCS/UAPSD-related enums/macros.
- Dependencies/integration: depends on kernel integer types plus `ETH_ALEN`, `list_head`; `ioctl_cfg80211.c` consumes `wlan_network`/`wlan_bssid_ex` heavily for scan, connect, IBSS, and BSS cache reporting.
- Risks/study notes: `wlan_bssid_ex` is `__packed` and carries variable-length IE payload via fixed tail buffer plus `ie_length`; callers must trust `ie_length` and size math. `get_wlan_bssid_ex_sz()` does no bounds check. Several legacy NDIS-style enums and duplicated aliases encode driver ABI assumptions.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/xmit_osdep.h`
- Purpose: OS/Linux-facing transmit header; declares packet-file helpers and transmit resource lifecycle APIs used by the platform-specific TX path.
- Important symbols: `struct pkt_file`, `NR_XMITFRAME`, `_rtw_xmit_entry`, `rtw_xmit_entry`, `rtw_os_xmit_schedule`, resource alloc/free helpers, packet readers, completion callbacks.
- Dependencies/integration: ties SKB/netdev types to driver-private TX objects (`xmit_frame`, `xmit_buf`, `xmit_priv`); implemented in `os_dep/xmit_linux.c` and wired into `net_device_ops` from `os_intfs.c`.
- Risks/study notes: header exposes low-level buffer-walking contract (`pkt_file`) that assumes SKB stability and correct length bookkeeping; all callers are responsible for respecting alignment/resource rules not expressed in the prototypes.

## `sources/bpf-next/drivers/staging/rtl8723bs/os_dep/ioctl_cfg80211.c`
- Purpose: cfg80211 glue layer for the RTL8723BS staging driver; maps Linux wireless operations into driver MLME/security/scan/AP/monitor-management flows and reports events back to cfg80211.
- Important symbols/configuration: static capability tables (`rtw_cipher_suites`, `rtw_rates`, `rtw_2ghz_channels`, `rtw_cfg80211_default_mgmt_stypes`), `rtw_spt_band_alloc()`, BSS helpers (`rtw_cfg80211_inform_bss`, `rtw_cfg80211_check_bss`), key paths (`cfg80211_rtw_add_key`, `rtw_cfg80211_set_encryption`, `rtw_cfg80211_ap_set_encryption`), connect/scan/AP ops, monitor netdev support, `rtw_cfg80211_ops`, `rtw_wdev_alloc/free/unregister`.
- Dependencies/integration: depends on cfg80211/nl80211/mac80211 types and many internal driver services from MLME, power, security, scan, TX, AP handling, and regulatory init (`rtw_regd_init`). `os_intfs.c` invokes `rtw_cfg80211_init_wiphy()`, `sdio_intf.c` invokes `rtw_wdev_alloc()`.
- Integration role: this is the user/kernel control-plane boundary for station/AP/IBSS/monitor behavior. It also translates driver scan/connect state into cfg80211 notifications and creates the `wiphy` object used by the rest of the stack.
- Risks: many stubs return success with no real implementation (`get_key`, `set_wiphy_params`, `stop_ap`, add/change station, txpower setters). Several paths build frame/IE offsets manually, so malformed lengths could cause subtle bugs. `cfg80211_rtw_mgmt_tx()` reports TX status optimistically before actual transmission. Power/scan denial and lock sequencing are easy regression points.
- Study notes: track three clusters first: scan/BSS reporting, security/key install, and virtual interface/monitor management. Those drive most externally visible behavior.

## `sources/bpf-next/drivers/staging/rtl8723bs/os_dep/os_intfs.c`
- Purpose: OS-facing driver core for network-device lifecycle, module parameters, driver-thread startup/shutdown, suspend/resume orchestration, and adapter default initialization.
- Important symbols/configuration: dozens of module params (`rtw_power_mgnt`, `rtw_ht_enable`, `rtw_bw_mode`, `rtw_ant_num`, etc.), `loadparam()`, `rtw_netdev_ops`, `rtw_init_netdev()`, `rtw_start_drv_threads()`, `rtw_init_default_value()`, `rtw_init_drv_sw()/rtw_free_drv_sw()`, `netdev_open()/netdev_close()`, suspend/resume helpers.
- Dependencies/integration: fills `registry_priv`, wires `ndo_start_xmit = rtw_xmit_entry`, calls cfg80211 init (`rtw_cfg80211_init_wiphy`), HAL init/deinit, MLME/XMIT/RECV/STA/PWR subsystems, and PM/BT coexistence hooks. `sdio_intf.c` builds on these lifecycle functions.
- Integration role: converts static module configuration into runtime registry state, then binds the adapter to Linux netdev semantics and PM semantics.
- Risks: many global module params become implicit ABI/config surface. Error unwinding is complex and crosses HAL, threads, netdev, cfg80211, and PM state. Some suspend/resume paths assume ordering between scan/link/threads and hardware power transitions.
- Study notes: understand `loadparam()` and `_netdev_open()` first; they define most runtime defaults and boot sequence assumptions.

## `sources/bpf-next/drivers/staging/rtl8723bs/os_dep/osdep_service.c`
- Purpose: small Linux utility layer for netdev allocation, buffer replacement, status normalization, RX handoff, and a lock-free circular pointer buffer.
- Important symbols: `RTW_STATUS_CODE()`, `_rtw_netif_rx()`, `rtw_alloc_etherdev[_with_old_priv]()`, `rtw_free_netdev()`, `rtw_buf_free()`, `rtw_buf_update()`, `rtw_cbuf_*`.
- Dependencies/integration: used by `os_intfs.c`/`sdio_intf.c` for netdev allocation and by broader driver code for generic buffer/cbuf utilities.
- Risks/study notes: `rtw_cbuf_*` is explicitly lock-free and requires correct producer/consumer discipline from callers. `rtw_free_netdev()` only frees when `pnpi->priv` is non-NULL; ownership rules matter when using `_with_old_priv()`.

## `sources/bpf-next/drivers/staging/rtl8723bs/os_dep/sdio_intf.c`
- Purpose: SDIO bus binding layer for RTL8723BS; registers the `sdio_driver`, probes/removes devices, initializes `dvobj`/adapter/netdev state, and handles PM suspend/resume hooks.
- Important symbols/configuration: `sdio_ids`, `rtl8723bs_sdio_driver`, IRQ glue (`sd_sync_int_hdl`, `sdio_alloc_irq/free_irq`), bus init/deinit (`sdio_init/deinit`, `sdio_dvobj_init/deinit`), adapter bring-up/teardown (`rtw_sdio_if1_init/deinit`), probe/remove, `rtw_sdio_suspend/resume`.
- Dependencies/integration: composes `devobj_init()`/`rtw_init_netdev()`/`rtw_init_drv_sw()`/`rtw_wdev_alloc()` from OS core, then binds SDIO host operations and HAL ops. `sdio_ops_linux.c` provides the actual SDIO register/data primitives used below this layer.
- Integration role: hardware entry point from the Linux SDIO subsystem into the driver’s adapter model.
- Risks: probe error unwinding is multi-stage and sensitive to partially initialized `wdev`/`pnetdev`/HAL state. Resume assumes `rtw_resume_common()` succeeds and only refreshes `last_scan_time` afterward. Removal tests for surprise removal via a direct SDIO read.
- Study notes: follow `rtw_drv_init()` and `rtw_dev_remove()` end-to-end; they show the real ownership graph between SDIO func, `dvobj_priv`, adapter, netdev, and wiphy.

## `sources/bpf-next/drivers/staging/rtl8723bs/os_dep/sdio_ops_linux.c`
- Purpose: low-level Linux SDIO I/O backend; wraps CMD52/CMD53 byte/block reads and writes, plus host-claim handling and repeated-error detection.
- Important symbols: `rtw_sdio_claim_host_needed()`, `rtw_sdio_set_irq_thd()`, `_sd_cmd52_read/write`, `sd_cmd52_read/write`, `sd_read8/sd_read32`, `sd_write8/sd_write32`, `_sd_read/_sd_write`, `sd_read/sd_write`.
- Dependencies/integration: depends on `sdio_func`, `dvobj_priv`, `sdio_data`, and continuous-I/O-error helpers from elsewhere in the driver; designed to avoid `sdio_claim_host()` when already running in the SDIO IRQ thread.
- Risks: surprise-removal detection is folded into I/O retry loops, so transport failures mutate adapter state. Only 32-bit accesses retry aggressively; other widths do not. Callers of underscore-prefixed functions must already hold the host claim.
- Study notes: the key invariant is “claimed host unless in SDIO IRQ thread.” That assumption is central to correctness and reentrancy.

## `sources/bpf-next/drivers/staging/rtl8723bs/os_dep/wifi_regd.c`
- Purpose: custom regulatory-domain setup for the RTL8723BS cfg80211 device, with a world-like 2.4 GHz policy and driver-specific channel flag application.
- Important symbols/configuration: `rtw_regdom_rd`, `_rtw_reg_apply_flags()`, `_rtw_reg_notifier_apply()`, `_rtw_regdomain_select()`, `_rtw_regd_init_wiphy()`, `rtw_regd_init()`, `rtw_reg_notifier()`.
- Dependencies/integration: used from `rtw_wdev_alloc()` in `ioctl_cfg80211.c`; consumes `mlmeextpriv.channel_set` and `rtw_ieee80211_channel_to_frequency()` to translate the driver’s channel plan into cfg80211 `wiphy->bands[]` flags.
- Risks/study notes: regulatory behavior is mostly hard-coded and limited to 2.4 GHz channels 1-13 in the visible regdomain. Actual enable/disable state is then overwritten by channel-plan application, so driver state can dominate cfg80211 defaults.

## `sources/bpf-next/drivers/staging/rtl8723bs/os_dep/xmit_linux.c`
- Purpose: Linux transmit-path implementation for SKB-backed traffic, TX resource allocation, queue wake/stop policy, multicast-to-unicast conversion in AP mode, and packet-file reading helpers.
- Important symbols: `rtw_remainder_len()`, `_rtw_open_pktfile()`, `_rtw_pktfile_read()`, `rtw_endofpktfile()`, `rtw_os_xmit_resource_alloc/free()`, `rtw_os_pkt_complete()`, `rtw_os_xmit_complete()`, `rtw_os_xmit_schedule()`, `_rtw_xmit_entry()`, `rtw_xmit_entry()`.
- Dependencies/integration: implements declarations from `xmit_osdep.h`; used by `netdev_ops` in `os_intfs.c` and by monitor TX conversion code in `ioctl_cfg80211.c`.
- Risks: AP multicast-to-unicast replication copies and rewrites destination MACs in software; failure falls back to normal multicast TX. Queue-stop heuristics differ by `wifi_spec` and can affect throughput/latency. `pkt_file` logic depends on consistent SKB length progression.
- Study notes: `_rtw_xmit_entry()` is the best top-level read for outbound data behavior; it shows gating, flow control, AP special handling, and final dispatch to core TX.

## `sources/bpf-next/drivers/staging/sm750fb/Kconfig`
- Purpose: Kconfig entry enabling the Silicon Motion SM750 framebuffer driver.
- Important symbols/configuration: `CONFIG_FB_SM750`, dependency on `FB && PCI && HAS_IOPORT`, selects framebuffer helper/blit helpers.
- Dependencies/integration: controls whether `sm750fb` is built; paired with the local `Makefile`.
- Risks/study notes: dual requirement of `PCI` and `HAS_IOPORT` matters because some SM750LE code paths still use legacy VGA I/O (`outb_p`) in the visible sources.

## `sources/bpf-next/drivers/staging/sm750fb/Makefile`
- Purpose: build manifest for the `sm750fb` module/object.
- Important symbols/configuration: `obj-$(CONFIG_FB_SM750) += sm750fb.o`; composite objects list includes core driver files plus DDK-style chip/power/mode/display/SW-I2C helpers.
- Dependencies/integration: defines the translation units that form the framebuffer driver when `CONFIG_FB_SM750` is enabled.
- Risks/study notes: the DDK-style layering is explicit here; `ddk750_*` files are not standalone utilities but part of the driver binary composition.

## `sources/bpf-next/drivers/staging/sm750fb/ddk750.h`
- Purpose: umbrella header for the SM750 DDK subset.
- Important symbols: includes `ddk750_reg.h`, `ddk750_mode.h`, `ddk750_chip.h`, `ddk750_display.h`, `ddk750_power.h`, `ddk750_swi2c.h`.
- Dependencies/integration: provides a single include point for code using chip/mode/display/power helpers.
- Risks/study notes: no logic here; its value is in showing the intended module layering and public surface.

## `sources/bpf-next/drivers/staging/sm750fb/ddk750_chip.c`
- Purpose: chip-identification and clock/VRAM initialization code for the SM718/SM750/SM750LE family, including PLL calculation/formatting and global HW bring-up.
- Important symbols: global `chip`, `sm750_get_chip_type()`, `sm750_set_chip_type()`, clock helpers (`get_mxclk_freq`, `set_chip_clock`, `set_memory_clock`, `set_master_clock`), `ddk750_get_vm_size()`, `ddk750_init_hw()`, `sm750_calc_pll_value()`, `sm750_format_pll_reg()`.
- Dependencies/integration: uses MMIO register helpers from `ddk750_chip.h` plus gate/power helpers from `ddk750_power.h`. `ddk750_mode.c` reuses the PLL routines.
- Integration role: provides the hardware-specific clocking and memory sizing primitives other SM750 display code builds on.
- Risks: chip type is a global singleton, so multi-device assumptions are weak. Clock programming clamps frequencies and approximates requested PLL values; exact output is not guaranteed. Some behavior differs sharply for SM750LE, including fixed clocks and optional legacy I/O programming.
- Study notes: `ddk750_init_hw()` is the main initialization narrative; `sm750_calc_pll_value()` is the core numeric routine worth validating if timing bugs appear.

## `sources/bpf-next/drivers/staging/sm750fb/ddk750_chip.h`
- Purpose: public chip/PLL/MMIO definitions for the SM750 DDK code.
- Important symbols: global `mmio750`, `peek32()/poke32()`, chip and clock enums, `struct pll_value`, `struct initchip_param`, chip/PLL API prototypes.
- Dependencies/integration: every `ddk750_*` C file depends on this header for register access and shared enums/structs.
- Risks/study notes: `peek32/poke32` assume `mmio750` is valid and mapped. The header exposes global-state access rather than per-device context, which simplifies code but limits isolation.

## `sources/bpf-next/drivers/staging/sm750fb/ddk750_display.c`
- Purpose: display-output control for panel/CRT routing, timing/plane enable, panel power sequence, DAC, and DPMS coordination.
- Important symbols: `set_display_control()`, `primary_wait_vertical_sync()`, `sw_panel_power_sequence()`, `ddk750_set_logical_disp_out()`.
- Dependencies/integration: uses register helpers and output bitfield macros from `ddk750_display.h`; calls `set_DAC()` and `ddk750_set_dpms()` from power code.
- Integration role: runtime display mux/control layer above raw timing programming.
- Risks: repeated read/write loops and vertical-sync polling can hang if hardware state is unexpected. `sw_panel_power_sequence()` only ORs bits on each step in the visible code, so “off” sequencing is not symmetrical here.
- Study notes: the `enum disp_output` bit-packing scheme from the header is the key to reading `ddk750_set_logical_disp_out()`.

## `sources/bpf-next/drivers/staging/sm750fb/ddk750_display.h`
- Purpose: encodes display-routing and enable-state commands as packed bitfield constants consumed by `ddk750_set_logical_disp_out()`.
- Important symbols: `PNL_2_*`, `PRI_TP_*`, `SEC_TP_*`, `CRT_2_*`, `DAC_*`, `DPMS_*`, `enum disp_output`.
- Dependencies/integration: tightly coupled to `ddk750_display.c`; abstracts register choices into composable enum values such as `do_LCD1_PRI` and `do_CRT_SEC`.
- Risks/study notes: this is effectively a mini command DSL; the upper “usage” bits tell the implementation which lower bits are meaningful. Readers should decode the offset/mask scheme before changing outputs.

## `sources/bpf-next/drivers/staging/sm750fb/ddk750_mode.c`
- Purpose: programs display timing registers and PLL selection for primary/secondary outputs, with SM750LE-specific display-control adjustments.
- Important symbols: `display_control_adjust_SM750LE()`, `program_mode_registers()`, `ddk750_set_mode_timing()`.
- Dependencies/integration: depends on `struct mode_parameter` and PLL helpers from `ddk750_chip.*`; writes raw timing registers defined in `ddk750_reg.h`.
- Integration role: timing-programming layer between abstract mode parameters and hardware registers.
- Risks: direct register programming plus busy-write loops can be fragile around reserved bits and vertical-sync timing. SM750LE supports only a fixed set of pixel-clock selections in the visible logic; unmatched modes fall back to a default clock bucket.
- Study notes: primary and secondary outputs are programmed through distinct register families and slightly different control semantics; keep those paths separate when tracing bugs.

## `sources/bpf-next/drivers/staging/sm750fb/ddk750_mode.h`
- Purpose: mode-timing data model for the SM750 display code.
- Important symbols: `enum spolarity`, `struct mode_parameter`, `ddk750_set_mode_timing()`.
- Dependencies/integration: consumed by `ddk750_mode.c`; pairs with `enum clock_type` from `ddk750_chip.h`.
- Risks/study notes: structure is a thin contract with no validation; callers must provide coherent totals, display ends, sync positions, and pixel clock.

## `sources/bpf-next/drivers/staging/sm750fb/ddk750_power.c`
- Purpose: power/gating control for SM750 blocks, including DPMS, chip power mode, and gate bits for 2D/DMA/GPIO/I2C engines.
- Important symbols: `ddk750_set_dpms()`, `sm750_set_power_mode()`, `sm750_set_current_gate()`, `sm750_enable_2d_engine()`, `sm750_enable_dma()`, `sm750_enable_gpio()`, `sm750_enable_i2c()`.
- Dependencies/integration: used by chip init and display control code; writes `POWER_MODE_CTRL`, gate registers, `SYSTEM_CTRL`, and `CRT_DISPLAY_CTRL`.
- Risks: behavior diverges for SM750LE versus other chips. Gate updates depend on the current power mode, so wrong mode selection can target the wrong register bank.
- Study notes: this file is the simplest place to understand engine gating before reading broader init/display flows.

## `sources/bpf-next/drivers/staging/sm750fb/ddk750_power.h`
- Purpose: public power-control header for DPMS/gate operations.
- Important symbols: `enum dpms`, `set_DAC(off)` macro, prototypes for power/gate helpers.
- Dependencies/integration: consumed by `ddk750_chip.c` and `ddk750_display.c`.
- Risks/study notes: `set_DAC` is a macro that directly performs MMIO reads/writes, so it inherits global `mmio750` and side-effect assumptions from `ddk750_chip.h`.
