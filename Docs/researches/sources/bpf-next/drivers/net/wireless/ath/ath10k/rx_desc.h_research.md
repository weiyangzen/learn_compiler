# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/rx_desc.h

Source group: `group-002725-f57661aae9f0`
Grouped report: `Docs/researches/groups/group-002725-f57661aae9f0_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/rx_desc.h`
- Purpose: wire-format definitions for ath10k RX descriptors shared with firmware/hardware. It models attention, MPDU/MSDU/PPDU start/end records, fragmentation metadata, encryption types, and firmware RX descriptor flags.
- Important symbols: `enum rx_attention_flags`, `enum htt_rx_mpdu_encrypt_type`, `enum rx_msdu_decap_format`, many `RX_*_MASK/LSB/BIT` macros, and packed structs such as `rx_mpdu_start`, `rx_msdu_start{,_v1}`, `rx_msdu_end{,_v1}`, `rx_ppdu_start`, `rx_ppdu_end{,_v1}`.
- Configuration/versioning: there are parallel layout variants for older/v1 targets and WCN3990/QCA99x0/QCA9984/QCA6174/QCA988x. The unions show that the same logical descriptor differs per chip family.
- Dependencies: Linux endianness/types (`__le32`, `__packed`) and `BIT()` from `<linux/bitops.h>`. Consumers must use the mask/shift macros plus endian conversion; these structs are not CPU-native objects.
- Integration role: this header is the ABI contract for RX path parsing, checksum/offload interpretation, peer lookup, decapsulation mode, PHY/radar/locationing metadata, and firmware crash/debug data extraction.
- Risks/study notes: layout correctness is critical; every field is endian-sensitive and tightly packed. Comments contain the real semantic contract, including when fields are only valid on first/last MSDU/MPDU. Variant mismatch between chip families would silently corrupt parsing.
