## `sources/bpf-next/drivers/net/wireless/ath/ath10k/htt_rx.c`
Purpose: core HTT target-to-host receive path for ath10k. It owns RX ring lifecycle, HTT indication parsing, RX descriptor decoding, A-MSDU/A-MPDU reconstruction, crypto/PN handling, delivery into mac80211, and several non-RX HTT events such as TX completion, BA session events, tx-fetch flow-control, and peer TX stats.

Important symbols/configuration:
- Ring management: `ath10k_htt_rx_alloc()`, `ath10k_htt_rx_free()`, `ath10k_htt_rx_ring_refill()`, `__ath10k_htt_rx_ring_fill_n()`, `ath10k_htt_rx_ring_free()`.
- RX assembly pipeline: `ath10k_htt_rx_amsdu_pop()`, `ath10k_htt_rx_handle_amsdu()`, `ath10k_htt_rx_h_ppdu()`, `ath10k_htt_rx_h_mpdu()`, `ath10k_htt_rx_h_undecap*()`, `ath10k_htt_rx_h_enqueue()`.
- HL/in-order variants: `ath10k_htt_rx_proc_rx_ind_hl()`, `ath10k_htt_rx_proc_rx_frag_ind_hl()`, `ath10k_htt_rx_in_ord_ind()`, `ath10k_htt_rx_pop_paddr32_list()`, `ath10k_htt_rx_pop_paddr64_list()`.
- HTT dispatcher and poll path: `ath10k_htt_t2h_msg_handler()`, `ath10k_htt_txrx_compl_task()`, `ath10k_htt_rx_hl_indication()`.
- ABI-sensitive choices come from `hw->rx_desc_ops`, `hw_params.target_64bit`, `bus_param.dev_type`, RX ring fill constants, and numerous HTT/RX descriptor flag bits.

Dependencies/integration:
- Depends heavily on Linux networking primitives (`sk_buff`, DMA APIs, NAPI, hash tables, timers, kfifo) plus mac80211/cfg80211 metadata structures.
- Integrates with ath10k peer/vif lookup, WMI-installed key state, HTT RX descriptor abstraction, tracing/debug helpers, and TX-side flow control from `htt_tx.c`.
- Bridges firmware HTT events into mac80211 RX, BA session control, TX completion cleanup, and per-peer airtime/statistics updates.

Risks:
- Very stateful and pointer-arithmetic-heavy: many `skb_put/pull/trim/push` operations depend on exact RX descriptor and decap layout.
- Ring corruption is handled by setting `htt->rx_confused`, effectively halting normal RX until reset.
- Locking is subtle: `rx_ring.lock`, `data_lock`, timers, NAPI queues, and RCU all interact.
- Crypto/fragment replay checks are partial and cipher-specific; monitor/offload/in-order paths diverge substantially.
- Several comments explicitly note best-effort or imperfect behavior, such as PPDU rate attribution and incomplete descriptor/reporting assumptions.

Study notes:
- Read this as a staged pipeline: ring pop -> PPDU metadata -> MPDU error/decrypt handling -> undecap -> queue -> NAPI delivery.
- Separate low-latency ring RX from high-latency (`HL`) indication RX early; they share concepts but not the same buffer format.
- The `ath10k_htt_rx_h_*` helpers are the most important conceptual seam: they convert firmware descriptor state into mac80211-visible RX status and frame shape.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/htt_tx.c`
Purpose: HTT host-to-target transmit control and data path. It allocates TX-side shared memory, manages pending MSDU IDs and TX queue state, builds HTT TX descriptors/commands, submits frames over HTC/HIF, and sends setup/configuration commands for RX ring, aggregation, fragment descriptor banks, and tx-fetch responses.

Important symbols/configuration:
- TX queue depth/flow control: `ath10k_htt_tx_txq_calc_size()`, `__ath10k_htt_tx_txq_recalc()`, `__ath10k_htt_tx_txq_sync()`, `ath10k_htt_tx_txq_update()`.
- Pending accounting: `ath10k_htt_tx_inc_pending()`, `ath10k_htt_tx_dec_pending()`, `ath10k_htt_tx_mgmt_inc_pending()`, `ath10k_htt_tx_mgmt_dec_pending()`, `ath10k_htt_tx_alloc_msdu_id()`.
- Memory setup: continuous TX buffers and fragment descriptors in 32/64-bit variants, plus optional `tx_q_state` DMA area and `txdone_fifo`.
- Frame submission: `ath10k_htt_mgmt_tx()`, `ath10k_htt_tx_hl()`, `ath10k_htt_tx_32()`, `ath10k_htt_tx_64()`.
- HTT control messages: version/stats requests, RX ring config, fragment bank config, aggregation config, and `ath10k_htt_tx_fetch_resp()`.

Dependencies/integration:
- Depends on HTC/HIF transport, DMA mapping, `idr`, `kfifo`, mac80211 TXQ APIs, and ath10k skb control metadata.
- Shares ABI with `htt_rx.c`: RX side consumes TX completions, tx-fetch indications, and mode-switch updates for peer flow control.
- Behavior is driven by `hw_params.target_64bit`, `continuous_frag_desc`, `disable_tx_comp`, firmware peer-flow-control feature bits, and TX mode (`RAW`, `NATIVE_WIFI`, `ETHERNET`, `MGMT`).

Risks:
- Descriptor construction is transport- and width-specific; 32-bit, 64-bit, and HL paths are distinct and easy to desynchronize.
- Error handling must unwind DMA mappings and MSDU IDs correctly; leaks or double-frees would be costly.
- Uses manual MIC tail extension for some protected management/raw frames, so payload length assumptions matter.
- The low-latency path bypasses normal HTC framing for TX data via scatter-gather HIF submission; that improves performance but raises coupling to firmware ABI and DMA layout.
- Queue depth encoding saturates into compact HTT state fields; peer-flow-control correctness depends on matching firmware interpretation.

Study notes:
- Treat this as two layers: resource management/allocation, then per-packet descriptor emission.
- The ops tables at the end are the best map of platform split: 32-bit LL, 64-bit LL, and HL choose different builders and setup messages.
- RX ring setup lives here because it is an HTT H2T control command, even though the runtime ring logic is in `htt_rx.c`.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/hw.c`
Purpose: chip-family-specific hardware description and low-level helper implementation. This file defines register maps, CE register layouts, chip capability tables, selected `hw_ops` callbacks, coverage-class register programming, QCA6174 PLL bring-up, and segmented diagnostic firmware download helpers.

Important symbols/configuration:
- Static chip descriptors: `qca988x_regs`, `qca6174_regs`, `qca99x0_regs`, `qca4019_regs`, `wcn3990_regs`; `qca*values`, `wcn3990_values`; `wcn3990_ce_regs`, `qcax_ce_regs`.
- Runtime helpers: `ath10k_hw_fill_survey_time()`, `ath10k_hw_diag_fast_download()`, `ath10k_hw_qca988x_set_coverage_class()`, `ath10k_hw_qca6174_enable_pll_clock()`.
- RSSI/HTT completion helpers: `ath10k_htt_tx_rssi_enable()`, `ath10k_htt_tx_rssi_enable_wcn3990()`, `ath10k_get_htt_tx_data_rssi_pad()`.
- Exported behavior is wrapped in `qca988x_ops`, `qca99x0_ops`, `qca6174_ops`, `qca6174_sdio_ops`, and `wcn3990_ops`.

Dependencies/integration:
- Relies on register definitions from `hw.h`, BMI register/memory access, HIF read/write/diag APIs, WMI debuglog control, and HTT completion structures.
- Feeds probe/init code with chip-specific constants and runtime callbacks.
- `ath10k_is_rssi_enable()` and pad-byte logic are used by HTT RX/TX completion parsing; CE register tables are used by bus/CE code not shown here.

Risks:
- PLL initialization is explicitly sequence-sensitive and busy-waits on hardware state; refactoring risk is high.
- Coverage class writes override firmware-managed MAC timing registers and depend on firmware resets being noticed through debug logging.
- Segmented diagnostic download mutates `CPU_ADDR_MSB` and handles 1 MiB windows manually; wrong address arithmetic would corrupt target memory.
- Survey wraparound handling is chip-specific and may intentionally drop busy-time reporting in one wraparound mode.

Study notes:
- Distinguish three descriptor layers: `hw_regs` for SoC/MMIO addresses, `hw_values` for general capabilities, and `hw_ce_regs` for CE block layout.
- `hw_ops` is the dynamic hook surface actually consumed elsewhere; most other tables are passive data.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/hw.h`
Purpose: central hardware/firmware contract header for ath10k. It defines chip IDs, firmware file naming and versioning, register macros, capability enums, target constants, CE register schemas, runtime hardware parameter structures, and helper inlines used across the driver.

Important symbols/configuration:
- Identity/versioning: device IDs, chip revisions, firmware API file names, board file names, firmware IE types, WMI/HTT op versions.
- Capability enums: `ath10k_bus`, `ath10k_hw_rev`, `ath10k_hw_txrx_mode`, `ath10k_hw_cc_wraparound_type`, `ath10k_hw_refclk_speed`.
- Core structs: `ath10k_hw_regs`, `ath10k_hw_ce_*`, `ath10k_hw_values`, `ath10k_hw_clk_params`, `ath10k_hw_params`, `ath10k_hw_ops`.
- Runtime feature surface in `ath10k_hw_params`: decap alignment, RX descriptor ops, target_64bit, RX ring fill level, firmware download quirks, peer counts, tx stats behavior, SAR/restart/credit policies, etc.
- Inline dispatch helpers: `ath10k_tx_data_rssi_get_pad_bytes()` and `ath10k_is_rssi_enable()`.

Dependencies/integration:
- Includes `targaddrs.h` and is consumed broadly by RX/TX/CE/WMI/BMI/core code.
- The macros alias runtime-selected register tables via `ar->regs` and `ar->hw_values`, so most “constants” are actually per-chip indirections.
- `ATH10K_HW_TXRX_*` values match RX undecap logic in `htt_rx.c` and TX packet-type encoding in `htt_tx.c`.

Risks:
- Large ABI/configuration surface: many constants encode firmware assumptions, not just host-side preferences.
- Macro-heavy register access can obscure which values are compile-time versus per-device runtime fields.
- The `ath10k_hw_params` struct is a high-impact compatibility matrix; changing one field can alter behavior in many subsystems.
- `MISSING` placeholders and legacy macros suggest some paths rely on partial register-model compatibility.

Study notes:
- For architecture study, start with `ath10k_hw_params`; it is the main runtime capability bundle.
- Use this file to decode why `htt_rx.c` and `htt_tx.c` branch on target width, decap mode, PLL, continuous fragment descriptors, and firmware quirks.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/leds.c`
Purpose: optional LED support layer that exposes a per-radio LED class device and drives the hardware GPIO through WMI commands.

Important symbols/configuration:
- `ath10k_leds_set_brightness_blocking()` updates `ar->leds.gpio_state_pin` and calls `ath10k_wmi_gpio_output()` when the device state is `ATH10K_STATE_ON`.
- `ath10k_leds_start()` reconfigures the LED GPIO on startup because firmware may reset it.
- `ath10k_leds_register()` creates the LED device named `ath10k-<wiphy>` with active-low semantics and `LEDS_GPIO_DEFSTATE_KEEP`.
- All behavior is gated by `ar->hw_params.led_pin != 0`.

Dependencies/integration:
- Depends on Linux LED core plus ath10k WMI GPIO helpers and `conf_mutex`.
- Integrates with board-specific `led_pin` configuration from hardware params and is meant to be called during start/register/unregister flows from core code.

Risks:
- No explicit error handling around WMI GPIO configure/output calls in this file.
- Brightness changes silently do nothing while firmware is not running.
- Active-low XOR logic must match board wiring; incorrect `led_pin` or polarity would invert behavior.

Study notes:
- This is a thin shim; the substantive hardware control lives in WMI GPIO operations and board capability selection.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/leds.h`
Purpose: compile-time wrapper for LED support, exposing real prototypes when `CONFIG_ATH10K_LEDS` is enabled and no-op stubs otherwise.

Important symbols/configuration:
- Public hooks: `ath10k_leds_unregister()`, `ath10k_leds_start()`, `ath10k_leds_register()`.
- Under `#else`, all three become inline stubs returning success or no-op behavior.

Dependencies/integration:
- Includes `core.h` only.
- Lets the rest of the driver call LED hooks unconditionally without scattering `#ifdef CONFIG_ATH10K_LEDS`.

Risks:
- When LED support is disabled, callers get silent success; missing LED behavior is therefore a build configuration issue rather than a runtime failure.

Study notes:
- Standard kernel optional-feature pattern; useful mainly for understanding why LED call sites stay simple elsewhere.
