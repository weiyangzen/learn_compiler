## `sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/phy.c`
- Purpose: core B43legacy PHY control for legacy B/G radios: register access, bring-up, calibration, LO tuning, TX power control, antenna diversity, and power-save bit management.
- Important symbols: `b43legacy_phy_lock/unlock()` serialize against microcode; `b43legacy_phy_init*()` select revision-specific init flows; `b43legacy_phy_lo_*()` measures and stores local-oscillator compensation; `b43legacy_phy_xmitpower()` adjusts `bbatt/rfatt/txctl1` from TSSI feedback; `b43legacy_phy_init_tssi2dbm_table()` derives the TSSI->dBm map from SPROM PA coefficients or static tables.
- Dependencies/integration: heavily uses MMIO/SHM helpers from `b43legacy.h/main.h`, radio helpers in `radio.c`, ILT programming via `ilt.h`, and bus/SPROM fields on `dev->dev->bus`; this is the central hardware-programming layer used during device init and periodic runtime recalibration.
- Risks: many chip/revision/vendor-specific magic constants, partially documented paths (`FIXME` in power control and LO code), IRQ-sensitive measurement loops with direct register twiddling, and multiple save/restore sequences that can corrupt state if ordering changes.
- Study notes: trace `b43legacy_phy_init()` by `phy->type/rev`; then follow `b43legacy_phy_init_pctl()`, LO measurement (`*_lo_*`), and `b43legacy_phy_xmitpower()` to understand the closed-loop power path.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/phy.h`
- Purpose: PHY-facing constants and public API for the b43legacy driver.
- Important symbols: antenna enums, interference-mode enums, PHY register routing macros (`B43legacy_PHY_OFDM`, `B43legacy_PHY_EXTG`), OFDM/G-PHY register definitions, version masks, and exported control functions such as `b43legacy_phy_init()`, `b43legacy_phy_xmitpower()`, and `b43legacy_power_saving_ctl_bits()`.
- Dependencies/integration: included by PHY, radio, sysfs, and TX/RX code; it is the shared ABI for register numbers and PHY service entry points inside the driver.
- Risks: several duplicated declarations (`b43legacy_put_attenuation_into_ranges`) and ambiguous comments (`FIXME rename`) show that parts of the register map are only partially understood.
- Study notes: use this file as the map from raw register numbers in `phy.c/radio.c` to semantic names; it makes the revision-specific code more readable.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/pio.c`
- Purpose: packet I/O path for chips using programmed I/O instead of DMA, including transmit queueing, completion handling, RX extraction, and queue suspend/resume.
- Important symbols: `b43legacy_setup_pioqueue()` allocates queue state; `pio_tx_packet()` pushes firmware TX headers plus payload into device FIFOs; `generate_cookie()/parse_cookie()` encode queue+slot identity into the TX status cookie; `b43legacy_pio_rx()` parses PIO RX/TX-status streams.
- Dependencies/integration: depends on `xmit.c` for firmware TX header generation and RX/TX status parsing, on MMIO helpers in `b43legacy.h`, and on mac80211 SKB/status APIs; `b43legacy_pio_init()` wires four device queues and sets IRQ mask workarounds for older cores.
- Risks: queue accounting (`tx_devq_used`, `tx_devq_packets`) must stay exact; old-core workaround ordering changes TX register writes; cookie decoding assumes valid queue pointers; PIO4 RX path multiplexes TX status rather than frame data.
- Study notes: the key flow is `b43legacy_pio_tx()` -> tasklet -> `pio_tx_packet()` -> firmware status -> `b43legacy_pio_handle_txstatus()`.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/pio.h`
- Purpose: PIO register definitions, queue structures, helpers, and CONFIG-gated stubs.
- Important symbols: FIFO register offsets (`B43legacy_PIO_TXCTL`, `...RXDATA`), control bits (`WRITELO`, `COMPLETE`, `SUSPEND`), queue sizing constants, `struct b43legacy_pioqueue`, and inline MMIO accessors `b43legacy_pio_read/write()`.
- Dependencies/integration: shared by `pio.c` and any caller switching between DMA and PIO; the `#ifdef CONFIG_B43LEGACY_PIO` split preserves buildability when PIO support is disabled.
- Risks: fixed cache sizing (`B43legacy_PIO_MAXTXPACKETS` = 256) and opaque device queue limits must stay consistent with cookie width and runtime accounting.
- Study notes: the struct fields mirror queue lifecycle states: free, software queued, and hardware running.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/radio.c`
- Purpose: radio-side control for channel selection, TX power, NRSSI calibration, interference mitigation, and low-level RF register access.
- Important symbols: `b43legacy_radio_read16/write16()` implement PHY-type-specific radio addressing; `b43legacy_radio_selectchannel()` programs channel/frequency and Japan/channel-14 quirks; `b43legacy_radio_init2050()` calibrates 2050 radios; `b43legacy_calc_nrssi_*()` and mitigation enable/disable routines implement interference handling.
- Dependencies/integration: tightly coupled to `phy.c` state (`phy->rev`, `gmode`, loopback gain, attenuation) and to ILT/SHM/MMIO helpers; called during bring-up, RF changes, runtime power tuning, and sysfs interference controls.
- Risks: extensive register save/restore stacks, deep revision branching, and stateful mitigation logic; mistakes here can break receive thresholds, LO compensation, or RF power without immediate compile-time signals.
- Study notes: follow three clusters separately: channel/power programming, NRSSI calibration, and interference mitigation stack save/restore.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/radio.h`
- Purpose: public radio-layer API and policy constants.
- Important symbols: default channel, TX antenna modes, interference-mode constants, exported control/calibration functions (`b43legacy_radio_selectchannel`, `...set_txpower_bg`, `...set_interference_mitigation`, NRSSI helpers).
- Dependencies/integration: included by PHY, rfkill, and sysfs code; this is the internal contract for RF programming in b43legacy.
- Risks: header exposes many mutable hardware operations directly, so call sites must already hold the right PHY/radio locks.
- Study notes: use alongside `radio.c` to distinguish policy-level entry points from raw register helpers.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/rfkill.c`
- Purpose: bridge hardware radio-disable state into mac80211/rfkill and actual RF on/off control.
- Important symbols: `b43legacy_is_hw_radio_enabled()` reads different MMIO paths for pre/post-rev3 devices; `b43legacy_rfkill_poll()` powers the bus if needed, detects switch changes, updates wiphy rfkill state, and synchronizes `phy.radio_on`.
- Dependencies/integration: depends on bus power management (`ssb_bus_powerup`, `ssb_device_enable/disable`), driver status tracking, and `radio.c` turn-on/off helpers.
- Risks: early-status shortcut for old chips intentionally returns enabled to avoid faults, so callers must tolerate stale state during resume/hibernation windows.
- Study notes: this file is small but important for understanding why radio power can change outside normal init/teardown paths.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/rfkill.h`
- Purpose: rfkill polling API surface.
- Important symbols: `b43legacy_rfkill_poll()` and `b43legacy_is_hw_radio_enabled()`.
- Dependencies/integration: consumed by whichever lifecycle code registers the rfkill polling hook; no local constants or config logic.
- Risks: none beyond the semantics inherited from `rfkill.c`.
- Study notes: mostly a thin declaration header.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/sysfs.c`
- Purpose: exposes manual interference-mitigation mode and short-preamble toggles via sysfs.
- Important symbols: parsers `get_integer()` / `get_boolean()`, `DEVICE_ATTR(interference, ...)`, `DEVICE_ATTR(shortpreamble, ...)`, and register/unregister helpers.
- Dependencies/integration: uses driver mutex plus IRQ spinlock, calls `b43legacy_radio_set_interference_mitigation()`, and mutates `wldev->short_preamble`; registration is only valid at `B43legacy_STAT_INITIALIZED`.
- Risks: sysfs writes directly alter live radio behavior; capability checks gate use, but string parsing is permissive and there is no richer validation beyond mode mapping.
- Study notes: this is one of the few explicit user-facing control surfaces in the legacy driver subset.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/sysfs.h`
- Purpose: declarations for sysfs attribute registration.
- Important symbols: `b43legacy_sysfs_register()` and `b43legacy_sysfs_unregister()`.
- Dependencies/integration: lightweight header used by core lifecycle code.
- Risks: none visible here.
- Study notes: only relevant when tracing device init/cleanup.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/xmit.c`
- Purpose: shared TX/RX framing logic for b43legacy, independent of whether the transport is DMA or PIO.
- Important symbols: PLCP helpers (`b43legacy_generate_plcp_hdr()`, ratecode mappers), `generate_txhdr_fw3()` for firmware v3 TX descriptors, `b43legacy_rx()` for RX metadata/decryption handling, and TX-status normalization (`b43legacy_handle_txstatus()`, `...handle_hwtxstatus()`).
- Dependencies/integration: fed by PIO/DMA paths; depends on mac80211 rate control/RTS helpers, device key table state, TSF reader, and radio-specific RSSI postprocessing.
- Risks: TX path mutates `info->control.rates[0].count` for retry accounting, so callers must understand the side effect; RX path does manual IV/ICV stripping based on decrypted frame metadata; malformed lengths lead to silent drops.
- Study notes: treat this as the “firmware wire format” layer for legacy chips: PLCP generation, TX descriptor packing, and RX descriptor unpacking live here.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/xmit.h`
- Purpose: TX/RX descriptor, PLCP, and status structure definitions plus helper macros.
- Important symbols: `struct b43legacy_txhdr_fw3`, `struct b43legacy_rxhdr_fw3`, `struct b43legacy_txstatus`, `struct b43legacy_hwtxstatus`, PHY/MAC TX control bit definitions, RX status bitfields, and key-index conversion helpers.
- Dependencies/integration: consumed by `xmit.c`, `pio.c`, and DMA-side code not shown here; it is effectively the internal ABI between host driver and old firmware/PIO/DMA status streams.
- Risks: packed wire structures and bitfields must match firmware expectations exactly; the key-index conversion helpers depend on firmware revision thresholds embedded in the driver.
- Study notes: keep this open while reading `pio.c` and `xmit.c`; many raw header sizes and bit tests come from here.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/Kconfig`
- Purpose: top-level configuration for modern Broadcom `brcm80211` drivers.
- Important symbols/config: `BRCMUTIL`, `BRCMSMAC`, `BRCMSMAC_LEDS`, `BRCM_TRACING`, `BRCMDBG`, plus inclusion of `brcmfmac/Kconfig`.
- Dependencies/integration: `BRCMSMAC` depends on `MAC80211` and `BCMA`; tracing/debug options fan out into both `brcmsmac` and `brcmfmac` builds.
- Risks: enabling `BRCMDBG` changes compile flags (`-DDEBUG` in Makefiles) and can pull in coredump support for `BRCMFMAC`.
- Study notes: this file is the build-time split between SoftMAC (`brcmsmac`) and FullMAC (`brcmfmac`) families.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/Makefile`
- Purpose: build entrypoint for `brcm80211` subdrivers.
- Important symbols/config: `subdir-ccflags-$(CONFIG_BRCMDBG) += -DDEBUG`; object selection for `brcmutil/`, `brcmfmac/`, and `brcmsmac/`.
- Dependencies/integration: maps Kconfig symbols to subdirectory builds.
- Risks: debug behavior is compile-time, not runtime; changing `CONFIG_BRCMDBG` materially changes code paths that are conditionally compiled elsewhere.
- Study notes: useful for understanding which tree pieces are in scope for a given kernel config.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/Kconfig`
- Purpose: config surface for the modern FullMAC `brcmfmac` driver and its bus/protocol variants.
- Important symbols/config: `BRCMFMAC`, hidden protocol selectors `BRCMFMAC_PROTO_BCDC` / `...MSGBUF`, and bus options `SDIO`, `USB`, `PCIE`.
- Dependencies/integration: `SDIO` and `USB` select BCDC; `PCIE` selects MSGBUF; all bus configs select `FW_LOADER`.
- Risks: protocol selection is implicit through bus choice; unsupported combinations are prevented here, so build/runtime assumptions in source rely on these selects.
- Study notes: the file explains why `bcdc.c` is relevant to SDIO/USB but not PCIE.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/Makefile`
- Purpose: object composition for the `brcmfmac` module.
- Important symbols/config: common include flags, base object list, protocol-conditional objects (`bcdc.o`, `msgbuf.o` families), bus-specific objects (`sdio.o`, `usb.o`, `pcie.o`), and optional `debug.o`, `tracepoint.o`, `of.o`, `dmi.o`, `acpi.o`.
- Dependencies/integration: also conditionally builds vendor plugin trees (`wcc`, `cyw`, `bca`) either as separate modules or linked-in core objects depending on whether `BRCMFMAC` is modular.
- Risks: the modular vs built-in split changes linkage for vendor plugins; symbol visibility and init ordering matter there.
- Study notes: this Makefile is the quickest view of `brcmfmac`’s architecture: core + protocol + bus + vendor overlay.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/acpi.c`
- Purpose: ACPI-based board data extraction for `brcmfmac`.
- Important symbols: `brcmf_acpi_probe()` reads the `module-instance` ACPI property to derive `settings->board_type` as `apple,<instance>`, and evaluates ACPI method `RWCV` to derive a 2-byte `antenna_sku`.
- Dependencies/integration: depends on ACPI core APIs and writes into `struct brcmf_mp_device` settings consumed later by firmware/board selection code.
- Risks: ACPI object typing and buffer length are only minimally validated; only two bytes of `RWCV` are preserved, so longer payload semantics are ignored here.
- Study notes: this is narrow platform glue, mainly for Apple/Asahi-style firmware naming.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/bca/Makefile`
- Purpose: build rules for the Broadcom-AP vendor plugin submodule.
- Important symbols/config: include path extensions and object list `core.o module.o` into `brcmfmac-bca.o`.
- Dependencies/integration: built as a separate module when `brcmfmac` is modular, otherwise equivalent core objects are linked from the parent Makefile.
- Risks: include paths reach parent and shared include dirs, so header naming collisions matter.
- Study notes: pairs with the parent Makefile’s plugin-selection logic.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/bca/core.c`
- Purpose: vendor-specific `fwvid` operations for Broadcom AP chipsets.
- Important symbols: `brcmf_bca_feat_attach()` clears `BRCMF_FEAT_SAE`; `brcmf_bca_alloc_fweh_info()` allocates event-handler storage sized to `BRCMF_BCA_E_LAST`; exported `brcmf_bca_ops`.
- Dependencies/integration: plugs into the `brcmf_fwvid_ops` interface; called by the vendor registration machinery to customize driver features and firmware event handling.
- Risks: hard-coded event ceiling (`212`) must match firmware expectations; disabling SAE is an explicit policy decision noted as provisional.
- Study notes: this file shows the vendor-overlay mechanism is small and capability-focused, not a separate driver stack.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/bca/module.c`
- Purpose: module wrapper registering/unregistering the BCA vendor ops.
- Important symbols: `brcmf_bca_init()`, `brcmf_bca_exit()`, `brcmf_fwvid_register_vendor()`, `MODULE_IMPORT_NS("BRCMFMAC")`.
- Dependencies/integration: depends on the parent `fwvid` registry and the exported `brcmf_bca_ops`.
- Risks: registration ordering matters if built as a plugin module; otherwise logic is straightforward.
- Study notes: this is pure module boilerplate around the real policy in `core.c`.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/bca/vops.h`
- Purpose: declaration convenience for BCA vendor ops.
- Important symbols: `extern const struct brcmf_fwvid_ops brcmf_bca_ops;` and `BCA_VOPS`.
- Dependencies/integration: used by the BCA plugin sources.
- Risks: none visible.
- Study notes: effectively a tiny namespacing header.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/bcdc.c`
- Purpose: Broadcom CDC/BCDC control and data protocol implementation used by `brcmfmac` over SDIO/USB-class buses.
- Important symbols: `struct brcmf_proto_bcdc_dcmd` for ioctl/DCMD exchange; `brcmf_proto_bcdc_msg/query_dcmd/set_dcmd()` for control path; `brcmf_proto_bcdc_hdrpush/hdrpull()` for per-packet headers; attach/detach hooks populate `drvr->proto` vtable; flow-control integration goes through `brcmf_fws_*`.
- Dependencies/integration: sits between `brcmf_pub` and `brcmf_bus_*` transport ops, and between data packets and the firmware-signaling (`fwsignal`) layer; selected by Kconfig for SDIO/USB.
- Risks: request/response pairing relies on monotonically increasing `reqid` and limited retry logic; control buffers are copied through a fixed internal message area; header parsing must reject wrong protocol versions and invalid interface indices cleanly.
- Study notes: split the file into control path (DCMD) and data path (BCDC header + FWS); that makes the design much easier to follow.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/bcdc.h`
- Purpose: public declarations for the BCDC protocol backend.
- Important symbols/config: attach/detach prototypes, TX flow/block completion hooks, `drvr_to_fws()`, and CONFIG-gated no-op stubs when `CONFIG_BRCMFMAC_PROTO_BCDC` is disabled.
- Dependencies/integration: included by common proto/bus code.
- Risks: callers relying on side effects must account for stubbed builds.
- Study notes: the compile-time stubs mirror the Kconfig protocol-selection model.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/bcmsdh.c`
- Purpose: SDIO transport glue for `brcmfmac`, covering probe/remove, CMD53 backplane access, packet I/O, scatter-gather, interrupts, suspend/resume, and WOWL-related power handling.
- Important symbols: interrupt registration (`brcmf_sdiod_intr_register/unregister`), backplane window management (`brcmf_sdiod_set_backplane_window`), packet transfer helpers (`recv/send_buf`, `recv/send_pkt`, `sglist_rw`, `ramrw`), freezer logic for suspend, and the `sdio_driver` probe/remove/PM ops.
- Dependencies/integration: binds `struct sdio_func` to `struct brcmf_bus` / `struct brcmf_sdio_dev`, delegates core protocol handling to `brcmf_sdio_*`, and relies on MMC/SDIO APIs plus ACPI/runtime-PM behavior.
- Risks: this is highly stateful transport code with many concurrency edges: OOB vs in-band IRQs, host-claimed sections, backplane window updates, suspend freezer coordination, and modular reprobe paths when power is cut.
- Study notes: understand it in layers: device discovery, interrupt setup, memory/data transfer primitives, then PM/suspend behavior.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/btcoex.c`
- Purpose: Bluetooth coexistence policy focused on DHCP windows, especially when SCO/eSCO traffic is active.
- Important symbols: `struct brcmf_btcoex_info` state machine storage; firmware register access via `brcmf_btcoex_params_read/write()`; `brcmf_btcoex_boost_wifi()` saves/restores BTC registers; `brcmf_btcoex_handler()` drives the timed DHCP opportunity/boost sequence; `brcmf_btcoex_set_mode()` is the public entry point.
- Dependencies/integration: uses cfg80211 vif context, firmware iovar access (`btc_params`), Linux timers/workqueues, and critical-protocol notifications (`cfg80211_crit_proto_stopped`).
- Risks: register save/restore is split into two phases with state flags; misordered start/end calls can leave coexistence parameters overridden; SCO detection is heuristic sampling of firmware parameter 27.
- Study notes: model it as a small timed state machine, not as generic BT coexistence support; the logic is specifically biased around DHCP latency.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/btcoex.h`
- Purpose: public BT coexistence control API.
- Important symbols: `enum brcmf_btcoex_mode` and attach/detach/set-mode prototypes.
- Dependencies/integration: included by cfg80211/core code driving coexistence around critical protocol windows.
- Risks: semantic naming is slightly counterintuitive here: `BRCMF_BTCOEX_DISABLED` is used to start the DHCP handling path in `btcoex.c`.
- Study notes: read this together with `brcmf_btcoex_set_mode()` to avoid misreading the enum names.
