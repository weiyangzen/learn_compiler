# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/trx_common.h

Source group: `group-002867-134cb7c3da8b`
Grouped report: `Docs/researches/groups/group-002867-134cb7c3da8b_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/trx_common.h`
Purpose: descriptor-field accessor library plus shared RX FW-info struct definition.

Important symbols/configuration: a large set of inline setters/getters for TX/RX descriptor fields, early-mode metadata writers, `enum rtl92d_rx_desc_enc`, and packed `struct rx_fwinfo_92d`.

Dependencies/integration: consumed by common TRX code and likely transport-specific TX paths elsewhere. These helpers encode the descriptor ABI exactly via `le32p_replace_bits()` / `le32_get_bits()`.

Risks/study notes: this header is effectively a hardware ABI spec. The packed layout and bit assignments must stay aligned with DMA descriptor format.
