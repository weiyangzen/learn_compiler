## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/dma.c`
Purpose: implements the brcmsmac DMA engine for Broadcom D11 hardware, including ring allocation, descriptor programming, RX/TX queue management, reset/enable flows, and AMPDU-aware TX batching.

Important symbols/configuration:
- `struct dma64desc`: 64-bit hardware descriptor layout with `ctrl1/ctrl2/addrlow/addrhigh`.
- `struct dma_info`: private software state for one DMA engine pair; tracks rings, indices, address-extension/alignment quirks, RX sizing, and `brcms_ampdu_session`.
- Register/bitfield macros such as `DMA64TXREGOFFS`, `DMA64RXREGOFFS`, `D64_XC_*`, `D64_RC_*`, `D64_CTRL*`; these encode the hardware ABI.
- Ring constraints: `D64RINGALIGN_BITS`, `D64MAXRINGSZ`, `D64MAXDD`; indices assume power-of-two ring sizes via `xxd()`.
- Control flags in `dma.dmactrlflags`: `DMA_CTRL_PEN`, `DMA_CTRL_ROC`, `DMA_CTRL_RXMULTI`, `DMA_CTRL_UNFRAMED`.

Dependencies:
- Linux DMA/memory APIs: `dma_alloc_coherent`, `dma_map_single`, `dma_unmap_single`.
- BCMA register access: `bcma_read32/write32/set32/mask32/maskset32`.
- Network buffer handling: `sk_buff`, `sk_buff_head`, `brcmu_pkt_buf_get_skb/free_skb`.
- brcms common layer AMPDU helpers: `brcms_c_ampdu_*`.
- Debug/trace hooks: `brcms_dbg_dma`, `trace_brcms_ampdu_session`.

Integration role:
- `dma_attach()` builds the DMA context from chip/bus parameters and allocates rings.
- `dma_rxinit()/dma_rxfill()/dma_rx()` back the receive path.
- `dma_txinit()/dma_txfast()/dma_getnexttxp()/dma_txreclaim()` back the transmit completion path.
- Works as the low-level transport beneath the higher brcms core/mac80211 glue.

Risks:
- Ring math depends on descriptor count being a power of two; misuse would silently corrupt indexing.
- Hardware alignment/address-extension probing is runtime and chip-revision sensitive; wrong assumptions can break DMA on specific cores.
- `dma_txenq()` frees the skb on DMA mapping failure but only returns `void`, so callers only learn indirectly through later accounting.
- RX multi-buffer handling drops giant frames unless `DMA_CTRL_RXMULTI` is enabled.
- Several reset/idle decisions rely on hardware pointer/status consistency; bogus status paths are logged but not deeply recovered.

Study notes:
- Read `dma64_dd_upd()` and `_dma_ddtable_init()` first; they define how software state maps into hardware descriptors/registers.
- TX availability is not just free ring space: `dma_update_txavail()` subtracts queued AMPDU frames too.
- AMPDU aggregation is finalized lazily in `dma_txfast()`/`dma_kick_tx()` based on queue fullness or idle hardware.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/dma.h`
Purpose: public DMA interface for brcmsmac and the shared hardware register definitions used by `dma.c`.

Important symbols/configuration:
- Direction constants: `DMA_TX`, `DMA_RX`.
- `struct dma64regs`: MMIO register ABI for each DMA channel.
- `enum txd_range`: reclaim semantics for `dma_getnexttxp()` and `dma_txreclaim()`.
- `struct dma_pub`: exported counters/control state visible outside `dma.c`.
- Inline `dma_spin_for_len()`: BCM47xx-specific workaround for RX length visibility races.

Dependencies:
- Linux timing/skbuff headers.
- Forward declarations from `types.h`.
- Consumers in the rest of brcmsmac use this as the narrow DMA API surface.

Integration role:
- Declares attach/init/reset/tx/rx/reclaim helpers used by the common wireless stack.
- Encapsulates the DMA engine so outside code mostly sees `struct dma_pub *`.

Risks:
- `DMA_RANGE_TRANSFERED` is misspelled in the enum; code is consistent locally, but the typo is part of the interface.
- `dma_spin_for_len()` is architecture/config dependent and mutates packet data directly under `CONFIG_BCM47XX`.

Study notes:
- This header is the contract boundary; `dma_pub` is intentionally much smaller than `dma_info`.
- Hardware register layout here must stay aligned with the MMIO programming in `dma.c`.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/led.c`
Purpose: integrates a board-defined “radio enabled” LED with the Linux LED subsystem and BCMA GPIO ownership.

Important symbols/configuration:
- SPROM-driven LED selection constants: `BRCMS_LED_NO`, `BRCMS_LED_BEH_MASK`, `BRCMS_LED_AL_MASK`, `BRCMS_LED_RADIO`.
- `brcms_radio_led_ctrl()`: raw GPIO on/off helper.
- `brcms_led_brightness_set()`: LED subsystem callback.
- `brcms_led_register()/brcms_led_unregister()`: lifecycle hooks.

Dependencies:
- mac80211 helpers such as `ieee80211_get_radio_led_name()`.
- BCMA chipcommon GPIO provider via `bcma_drv_cc`.
- SPROM GPIO behavior fields `gpio0..gpio3`.
- Linux LED and GPIO consumer/provider APIs.

Integration role:
- Called from driver probe/remove in `mac80211_if.c`.
- Exposes one LED class device named `brcmsmac-<wiphy>:radio` if SPROM marks a GPIO as radio LED.

Risks:
- Error path after `led_classdev_register()` failure leaks the requested GPIO descriptor in this function; only the successful remove path frees it.
- LED selection is limited to four SPROM GPIO descriptors and only the first matching “radio enabled” entry.
- Brightness handling is effectively boolean; nonzero brightness maps to GPIO 1.

Study notes:
- Board policy lives in SPROM, not hardcoded tables.
- `GPIO_ACTIVE_LOW` is inferred from SPROM polarity, so `gpiod_set_value()` still uses logical values.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/led.h`
Purpose: small feature-gated LED interface and state definition for brcmsmac.

Important symbols/configuration:
- `struct brcms_led`: stores class-device name buffer and owned `gpio_desc`.
- `CONFIG_BRCMSMAC_LEDS` conditional API: real declarations when enabled, inline no-op / `-ENOTSUPP` stubs otherwise.

Dependencies:
- Forward declaration of `struct gpio_desc`.
- Requires `struct brcms_info` from other headers for API signatures.

Integration role:
- Lets the rest of the driver call LED register/unregister unconditionally while compile-time configuration strips support cleanly.

Risks:
- Inline stubs return `-ENOTSUPP` for registration; callers must tolerate that as non-fatal if LED support is optional.
- Header does not include errno definitions itself, so it relies on indirect includes.

Study notes:
- This is intentionally minimal; all policy and subsystem interaction are in `led.c`.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/mac80211_if.c`
Purpose: primary Linux integration layer for brcmsmac. It binds the BCMA device, requests firmware, wires up `ieee80211_ops`, handles interrupts/tasklets/timers, and translates mac80211 events into brcms common-layer calls.

Important symbols/configuration:
- Module/device metadata: `brcms_coreid_table`, `MODULE_FIRMWARE`, optional `debug` module param.
- Static RF/channel/rate definitions: `brcms_2ghz_chantable`, `brcms_5ghz_nphy_chantable`, `legacy_ratetable`, and supported-band templates.
- `struct firmware_hdr`: on-disk firmware header entry format (`offset/len/idx`), used by firmware parsing helpers.
- `brcms_ops`: the mac80211 vtable covering TX, start/stop, interface lifecycle, BSS changes, scanning, AMPDU, TSF, flush, RFKill polling, etc.
- Driver entry points: `brcms_bcma_probe`, `brcms_remove`, suspend/resume, module init/exit.
- Timer/work helpers: `_brcms_timer`, `brcms_init_timer`, `brcms_add_timer`, `brcms_del_timer`, `brcms_free_timer`.
- Firmware helpers: `brcms_request_fw`, `brcms_release_fw`, `brcms_ucode_init_buf`, `brcms_ucode_init_uint`, `brcms_check_firmwares`.

Dependencies:
- BCMA bus/core APIs, mac80211/cfg80211, firmware loader, Linux IRQ/workqueue/tasklet facilities.
- Heavy reliance on the brcms common layer: `brcms_c_*`, debugfs hooks, regulatory setup, DPC/ISR handling.
- LED integration through `brcms_led_register/unregister`.

Integration role:
- This is the bridge between kernel wireless framework semantics and Broadcom core logic.
- Probe allocates `ieee80211_hw`, attaches the brcms common core, registers IRQ/hardware, applies regulatory info, and optionally LED support.
- Runtime callbacks mostly take `wl->lock`, then delegate to `brcms_c_*`.
- Interrupt flow is split into `brcms_isr()` plus deferred `brcms_dpc()` tasklet.

Risks:
- `memset(hw->priv, 0, sizeof(*wl));` uses `wl` before initialization; `sizeof(*wl)` is compile-time, but the expression is stylistically fragile.
- `brcms_request_fw()` returns immediately on partial failure without releasing already requested earlier firmware blobs.
- `brcms_ops_add_interface()` stores only one `wl->wlc->vif`; visible code does not support multiple concurrent interfaces.
- Several mac80211 notifications are logged as “implement” only, indicating incomplete feature coverage.
- `brcms_ops_start()` nests a misleading indentation pattern around `if (!wl->pub->up)`; logic is correct by C rules but easy to misread.
- Flush waits on `tx_flush_wq` with a timeout but ignores `drop`; semantics are weaker than some callers may expect.
- Suspend only flips `hw_up = false` in visible code; no visible hardware quiesce path beyond that.

Study notes:
- Read `brcms_attach()` and `ieee_hw_init()` first to understand object ownership and wireless capability exposure.
- The file is mostly orchestration; behavior details usually live in `brcms_c_*`.
- Firmware parsing is simple table walking keyed by `idx`; header/bin consistency is validated in `brcms_check_firmwares()`.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/mac80211_if.h`
Purpose: shared declarations for the Linux/mac80211-facing brcms layer, including device-private state, timer abstraction, firmware bookkeeping, and outward-facing helper prototypes.

Important symbols/configuration:
- `BRCMS_LEGACY_5G_RATE_OFFSET`: splits the shared rate table between 2.4 GHz and 5 GHz.
- `struct brcms_timer`: delayed-work based timer object with callback tracking and debug name.
- `struct brcms_if`: minimal per-interface struct with `subunit` and `pci_dev`.
- `struct brcms_firmware`: arrays of firmware binaries/headers and per-file entry counts.
- `struct brcms_info`: main driver-private object storing locks, waitqueue, timers, tasklet state, firmware state, `wiphy`, ucode, and LED objects.

Dependencies:
- Linux timer/IRQ/workqueue/LED APIs.
- `ucode_loader.h` and `led.h`.
- Many function prototypes are implemented in `mac80211_if.c` and called by the common layer.

Integration role:
- Defines the core per-device state exchanged between the BCMA/mac80211 glue and the common brcms code.
- Exposes interrupt, reset, bring-up/down, timer, and fatal-error helpers.

Risks:
- `struct brcms_if` still exposes `struct pci_dev *` even though visible integration is BCMA-based; this suggests legacy layering or mixed bus assumptions.
- The header declares `void brcms_timer(struct brcms_timer *t);`, but no visible implementation appears in the provided source set.

Study notes:
- `struct brcms_info` is the ownership hub for this subset; most visible subsystems hang off it.
- Timer lifetime is reference-counted indirectly through `callbacks`, which matters for shutdown sequencing in `brcms_free()`/`brcms_down()`.
