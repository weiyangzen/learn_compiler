## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/pcie.c`
- Purpose: PCIe transport implementation for `brcmfmac`, covering device discovery, firmware/NVRAM selection and download, shared-memory protocol setup, DMA ring allocation, interrupt handling, suspend/resume, and teardown.
- Important symbols/configuration: `struct brcmf_pciedev_info` is the central per-device state; `struct brcmf_pcie_shared_info` mirrors firmware-shared RAM metadata; `struct brcmf_pcie_ringbuf` wraps `brcmf_commonring`; `brcmf_pcie_fwnames[]` maps chip/revision to firmware names; `brcmf_reginfo_default` vs `brcmf_reginfo_64` switch register layouts for older vs rev>=64 PCIe cores.
- Integration role: exposes `brcmf_pcie_bus_ops` to the common bus layer, `brcmf_pcie_buscore_ops` to chip enumeration/reset logic, and registers a `pci_driver` via `brcmf_pcie_register()`. Successful `probe()` builds `brcmf_bus`, selects `BRCMF_PROTO_MSGBUF`, and later `brcmf_pcie_setup()` wires common rings/flowrings into `bus->msgbuf` before `brcmf_attach()`.
- Dependencies: heavy coupling to firmware loader (`brcmf_fw_*`), chip/core abstraction (`brcmf_chip_*`), msgbuf/commonring protocol (`brcmf_proto_msgbuf_*`, `brcmf_commonring_*`), module params/board data, Linux PCI/MSI/DMA APIs, and debug/trace helpers. OTP parsing is only used for some firmware vendors and feeds board-type fallback strings for Apple-specific firmware selection.
- Key flows: resource mapping via BAR0/BAR1; watchdog/core reset and download-state transitions; firmware boot handshake by polling the last RAM word for shared RAM address; shared RAM parsing decides protocol version and whether indices live in TCM or DMA memory; ring/scratch DMA buffers are published back into device RAM; threaded IRQ consumes mailbox data and wakes msgbuf receive processing.
- Risks: hardware/firmware-version sensitivity is high; many register offsets, mailbox bits, and protocol versions are chip-revision dependent. Error unwinds are long and stateful, so partial-init leaks or double-release bugs are a maintenance risk. Mailbox/D3 handshakes depend on timeouts and firmware cooperation. `txdata`/`txctl`/`rxctl` stubs return `0`, signaling that PCIe data/control transport is fully delegated to msgbuf rather than generic bus hooks.
- Study notes: focus on `brcmf_pcie_probe() -> brcmf_pcie_prepare_fw_request() -> brcmf_pcie_setup()` first, then ring initialization (`brcmf_pcie_init_ringbuffers()`), then IRQ/mailbox handling. The shared-memory offsets and ring-index mode switch are the core ABI between host driver and firmware.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/pcie.h`
- Purpose: minimal public header for the PCIe transport.
- Important symbols/configuration: `struct brcmf_pciedev` only links the generic `struct brcmf_bus *bus` with opaque transport-private `struct brcmf_pciedev_info *devinfo`.
- Integration role: gives other brcmfmac modules a stable handle type without exposing the large private PCIe state definition.
- Dependencies: relies on forward declarations from other headers; this file intentionally avoids including the full PCIe internals.
- Risks: very thin abstraction; most real behavior is hidden in `pcie.c`, so callers must not assume anything beyond the two pointer links.
- Study notes: treat this as the bridge type stored in `bus_priv.pcie`.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/pno.c`
- Purpose: preferred network offload / scheduled-scan orchestration for cfg80211 requests, including multi-request “bucket” composition for gscan-capable firmware.
- Important symbols/configuration: `struct brcmf_pno_info` stores active sched-scan requests; `BRCMF_PNO_MAX_BUCKETS` bounds simultaneous requests; `brcmf_pno_prep_fwconfig()` computes a common base scan period with `gcd()` and translates each request into firmware bucket cadence; `brcmf_pno_set_random()` programs randomized MAC scanning.
- Integration role: called from cfg80211-facing code to start/stop scheduled scans, attach/detach PNO state, publish wiphy limits, and later map firmware bucket indices back to Linux request IDs or match scan results to buckets.
- Dependencies: firmware iovar interface (`brcmf_fil_iovar_*`), cfg80211 request structures, firmware PNO/gscan structs from `fwil_types.h`, and random/MAC helpers from the kernel.
- Key flows: requests are stored in `reqs[]`, full firmware state is rebuilt on each add/remove, firmware is cleaned with `pfn=0` + `pfnclear`, then channel config, gscan bucket config, random MAC config, and SSID/BSSID match sets are programmed before re-enabling `pfn`.
- Risks: request storage is mutex-protected, but `brcmf_pno_store_request()` checks fullness before taking the lock, so saturation races are theoretically possible. Rebuild-on-change is simple but can briefly tear down scanning. Matching logic is SSID/BSSID based only; overlapping match sets across requests intentionally produce bucket bitmaps rather than uniqueness.
- Study notes: read `brcmf_pno_config_sched_scans()` as the main orchestration entry. The firmware ABI is mostly driven by iovar names: `"pfn_set"`, `"pfn_cfg"`, `"pfn_gscan_cfg"`, `"pfn_add"`, `"pfn_add_bssid"`, `"pfn_macaddr"`.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/pno.h`
- Purpose: public interface for PNO support.
- Important symbols/configuration: exports start/stop APIs, attach/detach lifecycle, wiphy capability setup, and helpers to map firmware bucket indices/results back to request IDs and bucket bitmaps. Constants define scheduler bounds such as `BRCMF_PNO_MAX_PFN_COUNT` and min/max scan periods.
- Integration role: consumed by cfg80211/core code that does not need the internal `struct brcmf_pno_info` layout.
- Dependencies: forward declarations for `struct brcmf_if`, `struct brcmf_cfg80211_info`, `struct wiphy`, and firmware network info structures.
- Risks: interface is narrow; callers must respect attach/detach ordering because the concrete state object is opaque here.
- Study notes: this header defines the external contract; implementation details like bucket packing and mutexing live entirely in `pno.c`.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/proto.c`
- Purpose: small protocol-dispatch layer that instantiates either BCDC or MSGBUF protocol handlers and validates the handler table.
- Important symbols/configuration: `brcmf_proto_attach()` allocates `struct brcmf_proto`, selects implementation from `drvr->bus_if->proto_type`, and requires key callbacks such as `tx_queue_data`, `hdrpull`, dcmd handlers, peer handlers, and `debugfs_create`. `brcmf_proto_detach()` calls the matching backend detach function.
- Integration role: isolates the rest of the driver from transport/protocol framing differences. PCIe uses `BRCMF_PROTO_MSGBUF`; SDIO/other paths can use `BRCMF_PROTO_BCDC`.
- Dependencies: `bcdc.h`, `msgbuf.h`, generic driver/core state, and Linux allocation APIs.
- Risks: failure path collapses many distinct backend errors into `-ENOMEM`, so caller diagnostics are coarse. Handler validation is partial: optional hooks are allowed elsewhere, but these core hooks must be installed.
- Study notes: this file is glue, not protocol logic. Real behavior lives in backend attach/detach implementations.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/proto.h`
- Purpose: protocol abstraction contract shared across the driver.
- Important symbols/configuration: `struct brcmf_proto` is a vtable for command transport, data transmit, address-mode config, TDLS peer updates, RX reorder, interface lifecycle hooks, init completion, and debugfs setup. `enum proto_addr_mode` distinguishes indirect vs direct addressing.
- Integration role: inline wrappers like `brcmf_proto_query_dcmd()`, `brcmf_proto_tx_queue_data()`, and `brcmf_proto_hdrpull()` let higher layers call protocol operations without backend knowledge. The wrappers also encode small policy, e.g. `hdrpull()` always receives a valid `ifp` pointer target.
- Dependencies: generic driver/interface types and `sk_buff`.
- Risks: wrappers assume `drvr->proto` and mandatory function pointers are valid, so attach-time validation in `proto.c` is critical. `brcmf_proto_is_reorder_skb()` aliases `skb->cb` into `struct brcmf_skb_reorder_data`, so any competing use of `skb->cb` must stay ABI-compatible.
- Study notes: this header is the best map of what a protocol backend must implement versus what is optional (`add_if`, `del_if`, `reset_if`, `init_done`).

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/sdio.c`
- Purpose: SDIO transport implementation, including clock/power management, firmware download, SDPCM framing, RX/TX data path, control path, interrupt/DPC/watchdog machinery, glomming, and suspend-related bus state.
- Important symbols/configuration: `struct brcmf_sdio` is the main runtime state; `struct brcmf_sdio_hdrinfo` describes SDPCM header parsing; `struct brcmf_sdio_count` tracks many debug counters; `brcmf_sdio_bus_ops` exposes the SDIO bus to the common layer; `brcmf_sdio_buscore_ops` provides low-level chip access during chip attach.
- Integration role: SDIO `probe()` allocates transport state, attaches chip info, requests firmware, then `brcmf_sdio_firmware_callback()` downloads firmware/NVRAM, enables function 2, configures host interrupts/watermarks, registers bus ops, and finally enters the common `brcmf_alloc()`/`brcmf_attach()` path. Data/control operations feed the BCDC protocol path rather than msgbuf.
- Dependencies: Linux MMC/SDIO core, chip/core abstractions, firmware loader, BCDC helpers, packet queue utilities, tracepoints, and many Broadcom-specific register conventions defined in `sdio.h`.
- Key flows: clock state machine (`CLK_NONE/SDONLY/PENDING/AVAIL`), KSO/save-restore handling, firmware download into RAM plus NVRAM placement, SDPCM RX header parsing and TX header packing, glom descriptor/superframe handling, DPC worker-driven interrupt bottom half, queued transmit with precedence and flow control, and blocking control frame request/response handling.
- Risks: very stateful concurrency. Interrupt/DPC/watchdog/control waits all coordinate through atomics, wait queues, timers, and workqueues. Small framing mistakes can desynchronize sequence numbers or cause retransmit storms. Glom handling and buffer alignment logic are ABI-sensitive and easy to regress. Firmware callback failure paths are complex and rely on releasing both function devices.
- Study notes: read in this order: probe/firmware bring-up, `brcmf_sdio_dpc()`, RX path (`brcmf_sdio_readframes()` and `brcmf_sdio_rxglom()`), TX path (`brcmf_sdio_txpkt_*()`), then clock/sleep helpers. This file defines the SDPCM wire format in comments and code; that is the critical host/firmware boundary.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/sdio.h`
- Purpose: SDIO transport public/private interface header, carrying register definitions, core data structures, state enums, and function declarations.
- Important symbols/configuration: `struct brcmf_sdio_dev` is the shared per-card wrapper around `func1`, `func2`, firmware names, IRQ state, SG capabilities, module params, and power state. `struct sdpcmd_regs` documents the SDIO core register block layout used by `offsetof()`-based access in `sdio.c`. Numerous macros define CCCR/F1 misc register offsets, watermark/clock bits, and watchdog timing.
- Integration role: provides the register and type ABI used by both `sdio.c` and lower-level SDIO helper code (`brcmf_sdiod_*`). Also exports externally visible SDIO lifecycle and helper functions such as `brcmf_sdio_probe()`, `brcmf_sdio_remove()`, `brcmf_sdio_isr()`, and `brcmf_sdio_sleep()`.
- Dependencies: Linux SDIO/MMC APIs, skb/firmware types, and firmware naming constants.
- Risks: many constants are literal hardware register offsets/bitfields; silent breakage is likely if reused incorrectly. `struct sdpcmd_regs` layout must stay aligned with hardware expectations because code uses `offsetof()` rather than explicit offsets everywhere.
- Study notes: pair this header with `sdio.c` comments on SDPCM framing. The register macro set is the main glossary for deciphering `sdio.c`.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/tracepoint.c`
- Purpose: tracepoint implementation unit plus centralized error logging helper.
- Important symbols/configuration: `CREATE_TRACE_POINTS` instantiates trace events declared in `tracepoint.h`. `__brcmf_err()` formats a `va_format`, emits either `dev_err()` or `pr_err()`, then publishes the same message through `trace_brcmf_err()`.
- Integration role: backs the custom `brcmf_err()` macro used elsewhere, allowing normal kernel logging and tracing subscribers to see the same error path.
- Dependencies: `bus.h` for `bus->dev`, `tracepoint.h` event definitions, and kernel `va_format`/print APIs.
- Risks: none obvious beyond normal formatted logging concerns. The helper assumes the tracepoint string formatting path is available when tracing is enabled.
- Study notes: this file is intentionally tiny; the interesting part is how logging is dual-published to printk and tracepoints.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/tracepoint.h`
- Purpose: trace event declarations for `brcmfmac`, with no-op fallbacks when `CONFIG_BRCM_TRACING` is disabled.
- Important symbols/configuration: defines trace system `brcmfmac`; events include `brcmf_err`, `brcmf_dbg`, `brcmf_hexdump`, `brcmf_bcdchdr`, and `brcmf_sdpcm_hdr`. The disabled-tracing path rewrites `TRACE_EVENT` and related macros into empty inline stubs so call sites compile away cleanly.
- Integration role: gives debug/logging code in transport and protocol layers a stable instrumentation surface without hard dependency on tracing being enabled. `trace_brcmf_sdpcm_hdr()` is especially relevant to SDIO framing inspection.
- Dependencies: Linux tracepoint infrastructure, `va_format`, and `trace/define_trace.h` inclusion discipline. It also expects `SDPCM_RX/TX/GLOM` constants, defining local fallbacks if absent.
- Risks: trace event field layouts are part of the tracing ABI for analysis tools; changing them would affect userspace decoders. The `__dynamic_array` lengths derive from runtime values, so event producers must pass sane buffers.
- Study notes: this header shows what the driver authors consider important observability points: errors, debug strings, raw hexdumps, BCDC headers, and SDPCM headers.
