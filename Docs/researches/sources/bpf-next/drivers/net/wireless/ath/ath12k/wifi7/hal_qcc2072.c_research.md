# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal_qcc2072.c

Source group: `group-002743-6699caecb232`
Grouped report: `Docs/researches/groups/group-002743-6699caecb232_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal_qcc2072.c`
- Purpose: QCC2072-specific HAL backend. It supplies the `qcc2072_regs` table, RX-descriptor accessors for the QCC2072 layout, REO TLV32 quirks, and the final `hal_qcc2072_ops` dispatch table.
- Important symbols/configuration: `qcc2072_regs` is the SoC MMIO map. `ath12k_hal_srng_create_config_qcc2072()` inherits WCN7850 SRNG config then patches REO command/status entry sizes to use `hal_reo_get_queue_stats_qcc2072` and `..._status_qcc2072`. `ath12k_hal_reo_status_dec_tlv_hdr_qcc2072()` skips the extra `tlv32_padding`.
- Dependencies: includes `hal_qcc2072.h` and reuses much of the WCN7850 configuration path via `ath12k_hal_srng_create_config_wcn7850()`. Descriptor decoding depends on RX field macros/types defined elsewhere.
- Integration role: this file adapts the generic Wi-Fi 7 helpers to a chip whose RX descriptor layout and REO status TLV format differ from QCN9274. The ops table mostly points back to common `ath12k_wifi7_hal_*` functions once the chip-specific layout details are handled.
- Risks: `ath12k_hal_rx_desc_get_msdu_src_link_qcc2072()` returns constant `0`, which looks like a stub or a “not available on this chip” choice; consumers must tolerate that. `qcc2072_regs` explicitly marks some REO LUT registers undefined, so any feature path that assumes those addresses exist must be gated elsewhere. RX descriptor field extraction is verbose and repetitive; layout mismatches would silently corrupt parsed metadata.
- Study notes: compare this file against `hal_qcn9274.c` to isolate what is truly chip-specific: register map, RX descriptor shape, and TLV32-vs-TLV64 REO command/status handling.
