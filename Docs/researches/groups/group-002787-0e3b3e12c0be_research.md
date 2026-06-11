## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/usb.c`
- Purpose: USB bus backend for `brcmfmac`, covering device probe/disconnect, firmware download over Broadcom bootrom control/bulk transfers, runtime control/data URB handling, suspend/resume, and registration of the USB driver.
- Important symbols/config: `brcmf_usbdev_info` is the main per-device state container; `brcmf_usb_bus_ops` wires this transport into the common bus layer; firmware selection is driven by `BRCMF_FW_DEF`, `brcmf_usb_fwnames`, and `brcmf_usb_prepare_fw_request`; bootrom protocol constants (`DL_*`, `TRX_*`, `BRCMF_POSTBOOT_ID`) define the download handshake and TRX validation.
- Dependencies/integration: integrates with Linux USB core (`usb_driver`, URBs, autosuspend APIs), the common `brcmfmac` bus/core/firmware stack (`brcmf_alloc`, `brcmf_attach`, `brcmf_fw_get_firmwares`, `brcmf_bus_change_state`), and BCDC protocol hooks (`brcmf_proto_bcdc_txcomplete`, `brcmf_proto_bcdc_txflowblock`).
- Risks: control path serializes with a single `ctl_op` bit and shared `ctl_urb`, so timeout/error handling is sensitive; asynchronous firmware load plus disconnect is explicitly synchronized with `dev_init_done`, indicating a real race surface; `brcmf_usb_dl_send_bulk()` returns `(ret == 0)`, so callers treat `0` as success and nonzero as failure, which is easy to misread.
- Study notes: trace the lifecycle `probe -> brcmf_usb_probe_cb -> dlneeded/fw download or attach -> brcmf_usb_up`; separate the bootrom path (`brcmf_usb_dl_*`) from runtime I/O (`brcmf_usb_tx`, `brcmf_usb_rx_complete`, control pkt helpers); queue management centers on `rx_freeq/rx_postq/tx_freeq/tx_postq`.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/usb.h`
- Purpose: small transport header defining USB bus state and request structures shared by the USB backend.
- Important symbols/config: `enum brcmf_usb_state` captures transport lifecycle (`DOWN`, download fail/done, `UP`, `SLEEP`); `struct brcmf_usbdev` is the public USB bus object seen by common bus code; `struct brcmf_usbreq` binds an URB to its skb and owner.
- Dependencies/integration: depends on `struct brcmf_bus`, `urb`, `sk_buff`, and the private `brcmf_usbdev_info` declared in `usb.c`; `brcmf_usbdev` is embedded first in `brcmf_usbdev_info`.
- Risks: ownership split between public `brcmf_usbdev` and private `brcmf_usbdev_info` means ordering matters; comment “MUST BE FIRST” in `usb.c` is ABI-like layout coupling.
- Study notes: read this with `usb.c`; almost every queue/control/data path manipulates `brcmf_usbreq`.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/vendor.c`
- Purpose: implements a cfg80211 vendor command that forwards Broadcom dongle commands (`dcmd`) from userspace to firmware and streams the reply back over netlink.
- Important symbols/config: `brcmf_cfg80211_vndr_cmds_dcmd_handler()` validates the vendor payload, copies optional input data into a temporary buffer, dispatches via `brcmf_fil_cmd_data_set/get`, and chunks replies into `PAGE_SIZE - 0x100` netlink messages with attributes `BRCMF_NLATTR_DATA` and `BRCMF_NLATTR_LEN`.
- Dependencies/integration: depends on cfg80211 vendor command plumbing, `struct brcmf_vndr_dcmd_hdr` from `vendor.h`, and firmware I/O helpers from `fwil.h`.
- Risks: user-controlled `offset`/`len` handling is guarded, but the interface is intentionally raw; reply chunking means callers must reassemble multi-part responses; `ret_len` is trusted as requested output size and clamped only to `BRCMF_DCMD_MAXLEN`.
- Study notes: the code is a thin bridge, not policy-heavy; useful entrypoint for understanding firmware ioctl exposure to userspace.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/vendor.h`
- Purpose: defines the vendor command IDs, nl80211 attributes, and request header format used by `vendor.c`.
- Important symbols/config: `BROADCOM_OUI`, `enum brcmf_vndr_cmds`, `enum brcmf_nlattrs`, and `struct brcmf_vndr_dcmd_hdr`.
- Dependencies/integration: consumed by cfg80211 vendor command registration and reply encoding.
- Risks: `magic` is documented but not validated in the visible handler, so it is protocol surface without visible enforcement here.
- Study notes: the `offset` field is central to how input payload is embedded after the fixed header.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/wcc/Makefile`
- Purpose: builds the WCC vendor plugin module for `brcmfmac`.
- Important symbols/config: `obj-m += brcmfmac-wcc.o`; object list is only `core.o` and `module.o`; include paths pull in parent `brcmfmac` headers and shared include dir.
- Dependencies/integration: this is a separate module layered on top of the main driver via the firmware-vendor registration API.
- Risks: plugin build depends on header layout staying stable across parent directories.
- Study notes: useful signal that vendor-specific logic is modularized rather than hardwired into the main transport/core.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/wcc/core.c`
- Purpose: provides WCC-specific firmware-vendor operations for `brcmfmac`.
- Important symbols/config: `brcmf_wcc_set_sae_pwd()` maps SAE password provisioning to `brcmf_set_wsec(..., BRCMF_WSEC_PASSPHRASE)`; `brcmf_wcc_alloc_fweh_info()` allocates event-handler storage sized to `BRCMF_WCC_E_LAST`; exported as `brcmf_wcc_ops`.
- Dependencies/integration: plugs into `struct brcmf_fwvid_ops`; depends on generic crypto/event handling types in `core.h`, `fwvid.h`, and cfg80211 crypto settings.
- Risks: `BRCMF_WCC_E_LAST` hard-codes event table size; if firmware emits larger event codes, allocation assumptions break.
- Study notes: very small shim; the interesting part is the ops contract, not complex local logic.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/wcc/module.c`
- Purpose: module init/exit wrapper that registers and unregisters the WCC firmware-vendor ops.
- Important symbols/config: `brcmf_wcc_init()`, `brcmf_wcc_exit()`, `MODULE_IMPORT_NS("BRCMFMAC")`, and registration against `BRCMF_FWVENDOR_WCC`.
- Dependencies/integration: relies on the common firmware-vendor registry in `fwvid.h` and the ops exported from `vops.h`.
- Risks: none beyond module registration lifecycle.
- Study notes: confirms WCC behavior is loaded dynamically, not compiled into a monolith.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/wcc/vops.h`
- Purpose: tiny declaration header for the WCC ops object.
- Important symbols/config: `extern const struct brcmf_fwvid_ops brcmf_wcc_ops;` and convenience macro `WCC_VOPS`.
- Dependencies/integration: included by the WCC module pieces.
- Risks: none visible.
- Study notes: purely linkage glue.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/xtlv.c`
- Purpose: helper implementation for packing Broadcom XTLV records with variable-width ID/length fields and optional 32-bit alignment.
- Important symbols/config: `brcmf_xtlv_header_size()`, `brcmf_xtlv_data_size()`, and `brcmf_xtlv_pack_header()`; option bits alter encoding between `u16/u16`, `u8/u8`, `u8/u16`, or `u16/u8`.
- Dependencies/integration: uses unaligned little-endian helpers and the public format definition in `xtlv.h`.
- Risks: `brcmf_xtlv_pack_header()` warns for unexpected option combinations rather than hard-failing; when `LENU8` is set it truncates `len` to 8 bits after `WARN_ON`.
- Study notes: this is a serialization utility; useful to inspect when tracing firmware command buffer layouts.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/xtlv.h`
- Purpose: public definition of the XTLV record layout and option flags.
- Important symbols/config: `struct brcmf_xtlv`, `enum brcmf_xtlv_option`, and prototypes for size/header packing helpers.
- Dependencies/integration: consumed by callers building firmware TLV buffers.
- Risks: `struct brcmf_xtlv` is nominal only; actual header width is option-dependent, so callers must not treat the struct as fixed wire layout in all cases.
- Study notes: read together with `xtlv.c` because the option semantics are implemented there.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/Makefile`
- Purpose: build manifest for the `brcmsmac` softmac driver.
- Important symbols/config: `brcmsmac-y` lists major functional units including MAC80211 interface, ucode loader, PHY layers, DMA, debug, and tracing; `obj-$(CONFIG_BRCMSMAC) += brcmsmac.o`; optional LED support gates `led.o`.
- Dependencies/integration: indicates this driver is an in-tree kernel object built from many internal subsystems plus PHY-specific files under `phy/`.
- Risks: ordering and feature gating are build-time integration points; trace support is built in via `brcms_trace_events.o`.
- Study notes: a good top-level map of module composition for the `brcmsmac` subset.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/aiutils.c`
- Purpose: BCMA/AI interconnect utility layer for `brcmsmac`, handling chipcommon discovery, clock/power setup, chip register access, and device-removed detection.
- Important symbols/config: `ai_attach()/ai_detach()` manage `struct si_info`; `ai_buscore_setup()` reads chipcommon/PMU capabilities; `ai_cc_reg()` is a masked read-modify-read helper; `ai_clkctl_init()`, `ai_clkctl_fast_pwrup_delay()`, and `ai_clkctl_cc()` implement clock control; `ai_epa_4313war()` toggles GPIO for external PA.
- Dependencies/integration: built on BCMA core accessors, chipcommon register offsets/macros, PMU helpers from `pmu.h`, and the public `si_pub/si_info` contract from `aiutils.h`.
- Risks: hardware-facing code is register- and revision-sensitive; many chip-specific constants are defined locally, but only a subset is used in the visible functions; `ai_slowclk_src()` is stubbed to always return XTAL, which may be intentional simplification for supported hardware.
- Study notes: most of the file is register/bitfield cataloging; the active control flow is concentrated in attach/clock helpers near the bottom.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/aiutils.h`
- Purpose: exports the AI interconnect abstraction and a large set of SoC/clock constants to the rest of `brcmsmac`.
- Important symbols/config: `struct si_pub` and `struct si_info`; register/clock constants such as `SI_CORE_SIZE`, `CCS_*`, and frequency bounds; APIs `ai_attach`, `ai_cc_reg`, `ai_clkctl_*`, `ai_deviceremoved`, `ai_epa_4313war`.
- Dependencies/integration: ties upper driver code to BCMA and PCI concepts while hiding concrete storage in `si_info`.
- Risks: this header is effectively hardware ABI for the rest of the driver; many inline getters assume `sih` points to a valid attached object.
- Study notes: use this as the reference for the public surface of `aiutils.c`; most constants are consumed by low-level MAC/PHY code.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/ampdu.c`
- Purpose: A-MPDU aggregation engine for `brcmsmac`, including capability enabling, per-session frame accumulation/finalization, dynamic preload tuning based on TX underflows, and TX status processing with BA bitmap handling.
- Important symbols/config: `struct ampdu_info` is central state; `brcms_c_ampdu_attach()` initializes policy such as BA window sizes, retry limits, RX factor, and per-TID enablement; `brcms_c_ampdu_add_frame()` and `brcms_c_ampdu_finalize()` build aggregate TX descriptors; `brcms_c_ampdu_dotxstatus()` and `_complete()` process ACK/BA results and retries; FFPLD logic (`brcms_c_ffpld_*`) adapts preload size / max MPDUs.
- Dependencies/integration: tightly coupled to `d11txh`/TX status definitions from `d11.h`, rate helpers, SCB state, DMA queues, SHM accessors, tracepoints, and mac80211 TX status reporting.
- Risks: highly stateful and hardware-format-sensitive; retry and BA bitmap math depend on sequence modulo logic and descriptor conventions; underflow adaptation changes aggregation limits dynamically, which can mask root-cause performance issues; comments note inherited behavior that may be questionable.
- Study notes: separate three concerns when reading: policy/init, session builder (`reset/add/finalize`), and completion/retry logic; `brcms_ampdu_session` is the cleanest entrypoint for understanding data flow.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/ampdu.h`
- Purpose: public declarations for the AMPDU subsystem plus the per-aggregate session object.
- Important symbols/config: `struct brcms_ampdu_session` tracks queued frames, byte limits, and DMA length; prototypes expose session operations and attach/detach/status helpers.
- Dependencies/integration: used by transmit path code that wants to accumulate packets before handing them to hardware.
- Risks: `max_ampdu_len`/`max_ampdu_frames` are only valid after the first frame seeds session parameters.
- Study notes: this header surfaces the reusable part of a much larger internal AMPDU implementation.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/antsel.c`
- Purpose: board-level antenna selection support, including capability detection from SPROM, translation between driver antenna configs and ucode bit patterns, and SHM programming of default TX/RX antenna settings.
- Important symbols/config: `brcms_c_antsel_attach()` detects `ANTSEL_2x3`/`ANTSEL_2x4` from SPROM and board flags; `brcms_c_antsel_init_cfg()` seeds default configs; `brcms_c_antsel_cfgupd()` writes `M_MIMO_ANTSEL_TXDFLT` and `M_MIMO_ANTSEL_RXDFLT`; conversion helpers map config IDs to/from ucode patterns.
- Dependencies/integration: depends on `antsel_info`/`brcms_antselcfg` types from unseen headers, SPROM contents via BCMA/SSB structures, and SHM write helpers in the low MAC layer.
- Risks: capability detection relies on board metadata and includes special-case hacks; lookup tables encode opaque GPIO/ucode patterns, so wrong table selection would mis-steer antennas.
- Study notes: understand three representations: stored config bytes, “antsel id”, and ucode-facing `mimo_antsel` pattern.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/antsel.h`
- Purpose: public API for the antenna selection subsystem.
- Important symbols/config: attach/detach/init plus helpers to derive antenna configs and decode selected antenna IDs.
- Dependencies/integration: used by transmit/rate code and initialization paths.
- Risks: opaque `antsel_info` lifetime is managed externally; caller must not use before attach/init.
- Study notes: intentionally narrow surface around a more table-driven implementation.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/brcms_trace_brcmsmac.h`
- Purpose: declares tracepoints for timer, DPC, and MAC interrupt status events under trace system `brcmsmac`.
- Important symbols/config: `TRACE_EVENT(brcms_timer)`, `TRACE_EVENT(brcms_dpc)`, and `TRACE_EVENT(brcms_macintstatus)`.
- Dependencies/integration: consumed through `brcms_trace_events.h`; `define_trace.h` inclusion is gated by `CONFIG_BRCM_TRACING`.
- Risks: trace format becomes part of tooling expectations once enabled.
- Study notes: these are operational tracing hooks, not normal logging.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/brcms_trace_brcmsmac_msg.h`
- Purpose: declares tracepoints for formatted message logging under trace system `brcmsmac_msg`.
- Important symbols/config: `DECLARE_EVENT_CLASS(brcms_msg_event)` plus concrete events `brcms_info`, `brcms_warn`, `brcms_err`, `brcms_crit`; `TRACE_EVENT(brcms_dbg)` captures debug level, function, and formatted message.
- Dependencies/integration: pairs directly with wrapper functions in `debug.c`.
- Risks: uses varargs-format tracing helpers and suppresses a GCC warning locally; trace message size/format affects overhead.
- Study notes: this is the bridge that mirrors printk-style messages into tracepoints.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/brcms_trace_brcmsmac_tx.h`
- Purpose: declares tracepoints for TX descriptors, TX status, and AMPDU session summaries under trace system `brcmsmac_tx`.
- Important symbols/config: `brcms_txdesc` copies a dynamic byte array of the descriptor, `brcms_txstatus` records core TX status fields, `brcms_ampdu_session` records aggregate sizing.
- Dependencies/integration: called from AMPDU/TX paths; descriptor snapshots depend on the `d11txh` binary layout.
- Risks: copying raw TX headers into trace buffers can be high-volume and format-sensitive.
- Study notes: useful instrumentation when correlating software aggregation decisions with hardware TX outcomes.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/brcms_trace_events.c`
- Purpose: instantiates tracepoints for the `brcmsmac` driver.
- Important symbols/config: `#define CREATE_TRACE_POINTS` before including `brcms_trace_events.h`; guarded out for sparse/checker.
- Dependencies/integration: standard kernel tracepoint pattern; linked as a separate object in the Makefile.
- Risks: none beyond normal tracepoint generation.
- Study notes: purely the compilation unit that materializes the trace declarations.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/brcms_trace_events.h`
- Purpose: aggregation header for all `brcmsmac` trace definitions, with no-op fallback macros when tracing is disabled.
- Important symbols/config: if `CONFIG_BRCM_TRACING` is off, `TRACE_EVENT` and `DEFINE_EVENT` collapse to inline stubs; includes the three trace headers.
- Dependencies/integration: included by production code so callsites compile regardless of tracing config.
- Risks: the local macro override pattern is subtle; include ordering matters.
- Study notes: this header explains why trace callsites need no extra `#ifdef` guards.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/channel.c`
- Purpose: channel/regulatory manager for `brcmsmac`, mapping SROM/world regulatory info into cfg80211 regdomains and per-rate transmit power limits, plus chanspec validation and application.
- Important symbols/config: `brcms_regdom_x2` and `cntry_locales` encode the visible built-in regulatory data; `brcms_c_channel_mgr_attach()` derives default/world regdomain from SPROM `alpha2`; `brcms_c_channel_reg_limits()` fills `struct txpwr_limits`; `brcms_reg_notifier()` applies cfg80211 regulatory changes and radio-disable logic.
- Dependencies/integration: depends on cfg80211/mac80211/regulatory APIs, PHY channel validity helpers, chanspec macros, STF/gmode/nmode setters, and low MAC `brcms_b_set_chanspec`.
- Risks: visible country table is extremely small in this subset, so most behavior falls back to `"X2"`; tx-power code uses many implicit conventions such as quarter-dBm encoding and “0 means copy from fallback value”; regulatory flags directly affect radio enablement.
- Study notes: read in layers: regulatory database, tx-power synthesis, chanspec validation, and notifier behavior; the local constraint clamp helper is straightforward and reused before applying a channel.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/channel.h`
- Purpose: public API/constants for channel management and tx-power/regulatory control.
- Important symbols/config: `BRCMS_TXPWR_DB_FACTOR`, locale/regulatory flag bits, and prototypes for attach/detach, chanspec validation, tx-power limit generation, channel application, and regdomain init.
- Dependencies/integration: used by main driver/channel consumers.
- Risks: tx-power flag constants are policy-significant and need to stay aligned with implementation expectations.
- Study notes: thin interface over the larger `channel.c` policy engine.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/d11.h`
- Purpose: large hardware interface header for Broadcom D11 MAC/PHY cores, defining register maps, DMA/TX/RX descriptor formats, shared-memory offsets, bitfields, and MAC statistics layout.
- Important symbols/config: `struct d11regs`, `struct d11txh`, `struct tx_status`, `struct d11rxhdr[_le]`, `struct macstat`, FIFO IDs, `D11REGOFFS()`, numerous `M_*` shared-memory offsets, and TX/RX status bit definitions such as `TX_STATUS_*`, `TXC_*`, `RXS_*`.
- Dependencies/integration: foundational ABI for nearly every low-level `brcmsmac` source file; trace, AMPDU, debug, and channel/power logic all depend on these layouts and offsets.
- Risks: this is effectively a binary contract with firmware/ucode/hardware; packing, alignment, endianness, and offsets must not drift; many helpers assume exact descriptor lengths (`D11_TXH_LEN`, `TXSTATUS_LEN`).
- Study notes: use it as a reference map rather than linear reading; for this subset, `struct d11txh`, `struct tx_status`, `struct macstat`, FIFO IDs, and SHM offsets are the highest-value areas.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/debug.c`
- Purpose: debugfs and logging/tracing support for `brcmsmac`.
- Important symbols/config: debugfs lifecycle `brcms_debugfs_init/exit/attach/detach/create_files`; readouts `brcms_debugfs_hardware_read()` and `brcms_debugfs_macstat_read()`; logging wrappers generated by `__brcms_fn(info/warn/err/crit)` and `__brcms_dbg()`.
- Dependencies/integration: ties into debugfs, seq_file, tracepoints from `brcms_trace_events.h`, and device logging APIs; macstat dump reads `core->macstat_snapshot` under `wl->lock`.
- Risks: debugfs output depends on live driver state and lock correctness; message wrappers duplicate output to both printk/device log and trace buffers, which affects verbosity/overhead when enabled.
- Study notes: this file is the bridge between internal driver state and operator-visible diagnostics.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/debug.h`
- Purpose: public declarations and macros for `brcmsmac` logging and debugfs helpers.
- Important symbols/config: `__brcms_info/warn/err/crit`, optional `__brcms_dbg`, and convenience macros `brcms_dbg_*`, `brcms_info`, `brcms_err`, etc.
- Dependencies/integration: callers pass a BCMA core pointer; macros route through `&(core)->dev`; debug tracing availability depends on `CONFIG_BRCMDBG` or `CONFIG_BRCM_TRACING`.
- Risks: comment explicitly warns these macros are unsafe before `brcms_c_attach()` completes because they assume initialized driver state.
- Study notes: important to understand the distinction between always-available severity wrappers and conditionally compiled debug-level wrappers.
