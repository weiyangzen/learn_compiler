## `sources/bpf-next/drivers/net/wireless/atmel/at76c50x-usb.c`
- **Purpose:** Legacy USB WLAN driver for Atmel AT76C503/505-family devices, bridging USB control/bulk transfers, firmware download, and `mac80211` station-mode operations.
- **Important symbols/config:** `dev_table` maps many USB IDs to `enum board_type`; `firmwares[]` + `MODULE_FIRMWARE()` define per-board blobs; debug mask `at76_debug` gates extensive trace paths; DFU constants/states drive internal firmware download; `hw_rates`, `at76_rates`, `at76_channels`, and `at76_supported_band` define the exposed 2.4 GHz capabilities.
- **Core flow:** `at76_probe()` loads/parses firmware (`at76_load_firmware()`), decides whether internal/external firmware must be downloaded, allocates `struct at76_priv`, then initializes MAC address/HW config and registers a `mac80211` device. Runtime TX/RX uses bulk URBs: `at76_mac80211_tx()` prepends an Atmel TX header, `at76_rx_tasklet()` strips the Atmel RX header and forwards frames via `ieee80211_rx_irqsafe()`.
- **Dependencies/integration:** Depends heavily on USB core (`usb_control_msg`, URBs), firmware loader, LED trigger API, cfg80211/mac80211, and packed protocol/layout definitions from `at76c50x-usb.h`. It integrates as a `usb_driver` and exposes one `NL80211_IFTYPE_STATION` interface.
- **Behavioral notes:** Device startup is split across firmware state machines (`at76_usbdfu_download()`, `at76_load_internal_fw()`, `at76_load_external_fw()`), post-start MIB programming (`at76_set_*` helpers), and scan/join workqueues (`at76_hw_scan()`, `at76_join()`, `at76_work_join_bssid()`).
- **Risks:** Very old security model: only WEP key handling is visible; many vendor/board-specific assumptions are hardcoded; several paths ignore return values or always return `0` to mac80211 (`start`, `hw_scan`, `join`-adjacent code), which can hide failures; promiscuous filter state is updated from an atomic callback with an explicit locking caveat; scan frequency is guessed heuristically from beacon/probe IEs.
- **Study notes:** Good entry points are `at76_probe()`, `at76_startup_device()`, `at76_mac80211_tx()`, `at76_rx_tasklet()`, and the MIB helpers. The driver uses a firmware-first device model, not PCI-style register programming.

## `sources/bpf-next/drivers/net/wireless/atmel/at76c50x-usb.h`
- **Purpose:** ABI/layout header for the Atmel USB driver: board IDs, command/MIB IDs, firmware header format, on-wire request/response structs, and the driver-private state container.
- **Important symbols/config:** `enum board_type`, command codes (`CMD_*`), MIB IDs (`MIB_*`), opmodes (`OPMODE_*`), WEP constants, default tunables (`DEF_*`), scan timing constants, and `CMD_COMPLETION_TIMEOUT`.
- **Protocol/layouts:** Defines packed hardware/firmware-visible structs such as `at76_card_config`, `at76_command`, `at76_req_scan`, `at76_req_join`, `mib_*`, `at76_fw_header`, and RX/TX buffer headers (`AT76_RX_HDRLEN`, `AT76_TX_HDRLEN`).
- **Integration role:** `struct at76_priv` is the hub for USB objects, work items, radio/scanning/WEP state, cached MIB buffer, firmware version, and `ieee80211_hw` handle. The `.c` file mutates this object under `priv->mtx`.
- **Dependencies:** Pulls in kernel/mac80211 constants like `ETH_ALEN`, `IEEE80211_MAX_FRAG_THRESHOLD`, `IW_ESSID_MAX_SIZE`, and little-endian types, so field sizes and offsets are part of driver/firmware compatibility.
- **Risks:** Packed layouts and offset-based MIB writes make field drift dangerous; `set_mib_buffer.index` is only `u8`, so all targeted fields must stay within that addressing model; WEP-only security structures reflect obsolete hardware capability.
- **Study notes:** Read this first when tracking USB control messages: almost every vendor/class request in the `.c` file serializes one of these packed structs.

## `sources/bpf-next/drivers/net/wireless/broadcom/Kconfig`
- **Purpose:** Top-level Kconfig gate for Broadcom wireless drivers.
- **Important symbols/config:** `WLAN_VENDOR_BROADCOM` is a menu boolean defaulting to `y`.
- **Integration role:** If enabled, it includes three subordinate menus: `b43`, `b43legacy`, and `brcm80211`.
- **Dependencies:** Pure Kconfig composition; no code dependencies.
- **Risks:** None in code terms; disabling this only hides suboptions from configuration, as the help text explicitly states.
- **Study notes:** This is the menu root for the Broadcom subset, not a build rule itself.

## `sources/bpf-next/drivers/net/wireless/broadcom/Makefile`
- **Purpose:** Top-level Broadcom wireless build aggregation.
- **Important symbols/config:** `CONFIG_B43` builds `b43/`, `CONFIG_B43LEGACY` builds `b43legacy/`, and both `CONFIG_BRCMFMAC` and `CONFIG_BRCMSMAC` route into `brcm80211/`.
- **Integration role:** Selects subdirectories, leaving each subtree to define its own final objects.
- **Dependencies:** Standard kernel kbuild `obj-*` expansion.
- **Risks:** None beyond normal config/build selection.
- **Study notes:** Useful for confirming that `b43` is a standalone submodule within the vendor tree.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/Kconfig`
- **Purpose:** Configuration surface for the `b43` mac80211 driver.
- **Important symbols/config:** Main symbol `B43` depends on `BCMA_POSSIBLE || SSB_POSSIBLE`, `MAC80211`, and `HAS_DMA`; selectable bus modes are split through `B43_BCMA` / `B43_SSB` and the bus choice. PHY feature toggles include `B43_PHY_G/N/LP/HT/LCN/AC`; optional facilities include `B43_SDIO`, `B43_LEDS`, `B43_HWRNG`, and `B43_DEBUG`.
- **Integration role:** Drives compilation units in `b43/Makefile` and feature guards in headers/sources.
- **Dependencies:** Selects `FW_LOADER`, `CORDIC`, and conditionally `BCMA`, `SSB`, `SSB_PCIHOST`, `SSB_DRIVER_PCICORE`, `SSB_SDIOHOST`.
- **Risks:** Some PHYs are marked `BROKEN` with explicit crash warnings (`LCN`, `AC`); build-time feature matrix is large, so behavior differs materially by config and bus.
- **Study notes:** This file explains why many source files are heavily `#ifdef`-guarded and why `b43` abstracts BCMA vs SSB.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/Makefile`
- **Purpose:** Per-feature object list for the `b43` module.
- **Important symbols/config:** Always-built core pieces include `main.o`, `bus.o`, `phy_common.o`, `sysfs.o`, `xmit.o`, `dma.o`, `pio.o`, `rfkill.o`, and `ppr.o`. PHY-specific objects are gated by `CONFIG_B43_PHY_*`; LEDs, SDIO, and debugfs are optional.
- **Integration role:** Produces `b43.o` from many feature slices, reflecting the Kconfig matrix.
- **Dependencies:** Directly mirrors `b43/Kconfig` options.
- **Risks:** Object composition changes significantly by config, so call graphs differ between kernels.
- **Study notes:** A quick map of subsystem boundaries: transport (`dma.o`, `pio.o`), bus (`bus.o`), RF/PHY (`phy_*`, `radio_*`, `lo.o`), and observability (`debugfs.o`, `sysfs.o`, `leds.o`).

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/b43.h`
- **Purpose:** Central interface header for the `b43` driver: MMIO/SHM constants, firmware metadata, bus/device state, QoS/key/DMA/PIO containers, and common inline accessors.
- **Important symbols/config:** Large register map (`B43_MMIO_*`), SHM offsets (`B43_SHM_*`), host flags (`B43_HF_*`), firmware headers (`b43_fw_header`, `b43_iv`, `b43_firmware`), and major runtime structs `b43_wldev` and `b43_wl`.
- **Integration role:** Shared contract across all `b43` source files. `b43_wldev` owns per-core state (PHY, DMA/PIO, firmware, keys, IRQ state), while `b43_wl` owns chip-global/mac80211-facing state (mutex, current interface, queues, LEDs, beacon/QoS work).
- **Dependencies:** Pulls in BCMA/SSB, mac80211, RNG, completion, and several local subsystem headers (`debugfs.h`, `leds.h`, `rfkill.h`, `bus.h`, `lo.h`, `phy_common.h`).
- **Inline helpers:** Bus-abstracted register accessors (`b43_read16/32`, `b43_write16/32`, block I/O), queue wake/stop wrappers, device power wrappers, mode/band helpers, and a debug-aware `B43_WARN_ON`.
- **Risks:** This file defines many ABI-like constants used in firmware/MMIO interaction; mistakes here cascade widely. `b43_wl` and `b43_wldev` clearly separate chip-global vs core-local locking/state, so misuse of the wrong layer would be easy.
- **Study notes:** Treat this as the architectural map: transport, firmware loading, radio/PHY, and mac80211 integration all converge here.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/bus.c`
- **Purpose:** Bus abstraction layer implementing `b43_bus_dev` operations for BCMA and SSB.
- **Important symbols/config:** `b43_bus_dev_bcma_init()` and `b43_bus_dev_ssb_init()` populate function pointers for power, enable/disable, register reads/writes, block transfers, and metadata extraction; `b43_bus_get_wldev()` / `b43_bus_set_wldev()` bridge driver-private storage.
- **Integration role:** Hides BCMA vs SSB differences from the rest of `b43`; higher layers use the function pointers exposed in `bus.h` and wrapped again by inlines in `b43.h`.
- **Dependencies:** BCMA/SSB APIs, plus an optional BCM47XX BCMA flush-write quirk for BCM4716.
- **Risks:** BCMA power-management hooks are stubbed to `0` with commented-out calls, so bus powerdown/powerup behavior is intentionally incomplete here; bus metadata correctness is critical because later subsystems inspect board/chip/core/SPROM fields.
- **Study notes:** Good file for understanding what the driver assumes every bus backend must provide.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/bus.h`
- **Purpose:** Declares the bus-neutral device wrapper and bus-detection helpers.
- **Important symbols/config:** `enum b43_bus_type`, `struct b43_bus_dev`, bus function-pointer table, cached board/chip/core metadata, and helpers `b43_bus_host_is_pcmcia()`, `b43_bus_host_is_pci()`, `b43_bus_host_is_sdio()`.
- **Integration role:** This is the type boundary between core driver logic and BCMA/SSB transport specifics.
- **Dependencies:** Expects BCMA/SSB types to be visible when corresponding configs are enabled.
- **Risks:** Because the union stores either `bcma_device *` or `ssb_device *`, correct `bus_type` tagging is essential; several later quirks branch on these helpers.
- **Study notes:** Pair with `bus.c`; the header shows what information is normalized for the rest of the driver.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/debugfs.c`
- **Purpose:** Debug-only debugfs interface for low-level inspection and manual control.
- **Important symbols/config:** Per-file handlers expose SHM and MMIO 16/32-bit read/write access, TX status log dumping, manual controller restart, LO calibration state dumping, and dynamic debug feature toggles.
- **Integration role:** Registered under a module root directory via `b43_debugfs_init()`/`exit()`, with per-device subdirectories from `b43_debugfs_add_device()`. All file I/O is serialized under `wl->mutex`.
- **Dependencies:** Requires `CONFIG_B43_DEBUG`; depends on helper APIs from unseen code such as `b43_shm_read*`, `b43_controller_restart()`, and LO/PHY structures.
- **Behavioral notes:** `b43_debugfs_read()` caches a generated 16 KiB text buffer per file until EOF; `b43_debug()` can force maximum module verbosity when any dynamic feature is enabled.
- **Risks:** The write interfaces permit direct SHM/MMIO modification, which is powerful but unsafe; bounds/alignment checks exist, but users can still destabilize hardware state. Manual restart is triggered by writing `'1'`.
- **Study notes:** This is observability and bring-up tooling, not part of the functional datapath. `txstat` and `loctls` are the highest-signal runtime diagnostics from visible code.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/debugfs.h`
- **Purpose:** Public debugfs interface and per-device debug bookkeeping, with no-op fallbacks when debugging is disabled.
- **Important symbols/config:** `enum b43_dyndbg`, `B43_NR_LOGGED_TXSTATUS`, `struct b43_txstatus_log`, `struct b43_dfs_file`, and `struct b43_dfsentry`.
- **Integration role:** Lets core code query dynamic debug state (`b43_debug()`), add/remove device debugfs nodes, and log TX status entries.
- **Dependencies:** Entire real implementation is under `CONFIG_B43_DEBUG`; otherwise inline stubs compile the rest of the driver without feature-specific `#ifdef` noise.
- **Risks:** `struct b43_dfsentry` contains many cached pointers/buffers and register targets, so lifetime must stay aligned with device teardown.
- **Study notes:** Useful for understanding which debug features the rest of the driver can test at runtime without sprinkling config checks everywhere.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/dma.c`
- **Purpose:** DMA transport implementation for `b43`: descriptor formats, ring allocation, controller setup/reset, TX mapping, RX replenishment, and TX status completion.
- **Important symbols/config:** Separate ops tables for 32-bit and 64-bit DMA (`dma32_ops`, `dma64_ops`); ring constructors/destructors (`b43_setup_dmaring()`, `b43_destroy_dmaring()`); main entry points `b43_dma_init()`, `b43_dma_tx()`, `b43_dma_rx()`, `b43_dma_handle_txstatus()`, and suspend/resume helpers.
- **Integration role:** One of the two packet I/O backends (`DMA` vs `PIO`). TX queues are mapped to AC rings; RX ring 0 is configured using firmware-header-format-dependent buffer/frame offsets. Completion feeds back into mac80211 with `ieee80211_tx_status_skb()`.
- **Dependencies:** DMA mapping API, bus MMIO helpers from `b43.h`, firmware format metadata (`dev->fw.hdr_format`), TX header generation/status translation from unseen `xmit/main` code, and queue management in `b43_wl`.
- **Behavioral notes:** TX consumes two slots per frame (driver-generated TX header + payload). Cookies encode ring index and slot in 16 bits. RX buffers are intentionally “poisoned” to detect DMA failures. There are explicit workarounds for address-translation quirks and hardware requiring 8 KiB-aligned ring memory for 64-bit DMA.
- **Risks:** Complex ownership and recovery logic: mapping failures fall back to `GFP_DMA` bounce buffers; out-of-order TX status can trigger controller restart for open firmware; RX oversize frames are dropped; a mistaken ring/accounting bug would leak SKBs or stall queues.
- **Study notes:** Key sequences are `b43_dma_init()` -> `b43_setup_dmaring()` -> `dmacontroller_setup()` for bring-up, and `b43_dma_tx()` / `b43_dma_handle_txstatus()` for the TX lifecycle.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/dma.h`
- **Purpose:** DMA register/descriptor definitions and public interfaces for `dma.c`.
- **Important symbols/config:** Full 32-bit and 64-bit DMA register layouts, descriptor bitfields, ring sizing constants, RX frame offsets/buffer sizes, pointer poison helpers, `enum b43_dmatype`, `enum b43_addrtype`, `struct b43_dmadesc_meta`, `struct b43_dma_ops`, and `struct b43_dmaring`.
- **Integration role:** Encodes the hardware-facing descriptor ABI and the software ring bookkeeping layout used throughout DMA transport.
- **Dependencies:** Uses `IEEE80211_MAX_FRAME_LEN`, `ERR_PTR`, and core `b43` types.
- **Risks:** Register and descriptor bit definitions are hardware contracts; wrong values would silently corrupt TX/RX. The flexible-array `meta[]` and cached `txhdr_cache` make sizing logic important.
- **Study notes:** Read together with `dma.c`; this header tells you what each ring object must track and what controller state is touched.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/leds.c`
- **Purpose:** LED policy and LED subsystem integration for `b43`.
- **Important symbols/config:** `b43_led_turn_on/off()`, `b43_led_update()`, async worker `b43_leds_work()`, LED class callback `b43_led_brightness_set()`, SPROM-driven mapping in `b43_led_get_sprominfo()`/`b43_map_led()`, and lifecycle functions `b43_leds_register/init/exit/stop/unregister`.
- **Integration role:** Maps device/SPROM-specific LED meanings onto generic mac80211 triggers (`tx`, `rx`, `radio`, `assoc`) and drives GPIO bits via `B43_MMIO_GPIO_CONTROL`.
- **Dependencies:** LED subsystem, mac80211 LED trigger naming helpers, SPROM fields from the normalized bus device, and RF-kill/radio state from `b43_wldev`.
- **Behavioral notes:** Hardware state is updated in a work item queued from the LED subsystem callback; several default mappings are hardcoded when SPROM contains no LED info (`0xff` entries).
- **Risks:** LED semantics are board-specific and partially heuristic; state reads are intentionally racy but repaired by follow-up work; the code assumes up to four GPIO-backed LEDs.
- **Study notes:** This file is mostly policy glue. The meaningful hardware contract is “GPIO bit N active-high/low corresponds to LED behavior X”.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/leds.h`
- **Purpose:** LED data structures and conditional API surface.
- **Important symbols/config:** `struct b43_led`, `struct b43_leds`, `B43_MAX_NR_LEDS`, SPROM encoding bits (`B43_LED_BEHAVIOUR`, `B43_LED_ACTIVELOW`), and `enum b43_led_behaviour`.
- **Integration role:** Gives `b43_wl` a fixed set of logical LEDs (`tx`, `rx`, `radio`, `assoc`) while allowing board/SPROM remapping at registration time.
- **Dependencies:** Real definitions depend on `CONFIG_B43_LEDS`; stub inline functions remove call-site clutter when LEDs are disabled.
- **Risks:** Behavior enum includes a `B43_LED_WEIRD` placeholder comment, suggesting incomplete semantic clarity for some SPROM values.
- **Study notes:** Helpful for understanding the split between logical LED roles and physical GPIO/SPROM mappings.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/lo.c`
- **Purpose:** G-PHY local oscillator calibration and maintenance logic, including DC lookup-table refresh for hardware power control.
- **Important symbols/config:** Calibration search/manipulation functions (`b43_calibrate_lo_setting()`, `b43_get_calib_lo_settings()`, `b43_lo_g_adjust()`), measurement helpers (`lo_measure_feedthrough()`, `lo_measure_txctl_values()`, `lo_measure_gain_values()`), maintenance entry points (`b43_lo_g_maintenance_work()`, `b43_lo_g_init()`, `b43_lo_g_cleanup()`), and DC-table update path `b43_gphy_dc_lt_init()`.
- **Integration role:** This is an RF calibration subsystem used by G-PHY hardware to minimize LO leakage and maintain transmit quality as attenuation/power settings change.
- **Dependencies:** Depends on PHY/radio helpers from unseen code (`b43_phy_*`, `b43_radio_*`, `b43_mac_suspend/enable`, channel switching, dummy transmission, attenuation comparators). Uses SHM for power-vector reads and SPROM boardflags for analog path quirks.
- **Behavioral notes:** Calibration results are cached per `(bbatt, rfatt)` pair in a linked list with expiry; hardware-power-control devices also maintain a 32-entry DC lookup table mirrored into PHY registers.
- **Risks:** This is highly hardware-specific analog tuning code with many magic values, revision checks, and timing delays. Small changes can degrade RF behavior rather than fail obviously. Some assertions/comments explicitly note quirks or unresolved cases.
- **Study notes:** The central pattern is “save hardware state -> force measurement mode -> probe feedthrough across candidate settings -> cache best `(I,Q)` pair -> restore state”. Start with `b43_calibrate_lo_setting()`.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/lo.h`
- **Purpose:** Public types/constants for G-PHY local oscillator calibration.
- **Important symbols/config:** `struct b43_loctl`, `struct b43_lo_calib`, `struct b43_txpower_lo_control`, `B43_DC_LT_SIZE`, and expiry constants `B43_LO_CALIB_EXPIRE`, `B43_LO_PWRVEC_EXPIRE`, `B43_LO_TXCTL_EXPIRE`.
- **Integration role:** Defines the cached calibration model used by `lo.c` and referenced through PHY state elsewhere.
- **Dependencies:** Relies on attenuation list/types from `phy_g.h`.
- **Risks:** Expiry timing is part of functional behavior; the comments show these are tuned to periodic maintenance cadence.
- **Study notes:** Read this before `lo.c` to understand the cache/table model: per-attenuation calibration list plus optional hardware DC lookup table.
