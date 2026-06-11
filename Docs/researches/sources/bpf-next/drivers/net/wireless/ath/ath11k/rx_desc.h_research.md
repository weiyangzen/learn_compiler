# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/rx_desc.h

Source group: `group-002736-8d8a120c7456`
Grouped report: `Docs/researches/groups/group-002736-8d8a120c7456_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/rx_desc.h`
Purpose: hardware-facing RX descriptor definitions for ath11k. This header describes the binary/TLV layout the driver expects from RXDMA/REO/OLE/crypto across multiple chip families.

- Important symbols/config:
  - Enums classify RX filter reason, SW frame group, decap type, decrypt status, PHY/MSDU metadata, and RXDMA destination rings.
  - Large `#define` set uses `BIT()`/`GENMASK()` to name exact bitfields in descriptor words such as `RX_ATTENTION_INFO1_*`, `RX_MPDU_START_INFO*`, `RX_MSDU_START_INFO*`, `RX_MSDU_END_INFO*`, `RX_MPDU_END_INFO1_*`.
  - `__packed` structs define wire layouts: `rx_attention`, per-SoC `rx_mpdu_start_*`, `rx_msdu_start_*`, `rx_msdu_end_*`, `rx_mpdu_end`, and full `hal_rx_desc_*`.
  - Top-level `struct hal_rx_desc` is a union of `ipq8074`, `qcn9074`, and `wcn6855` layouts.
  - Padding constants and `HAL_RX_DESC_HDR_STATUS_LEN` are layout-critical.
  - RU allocation constants at end appear to support HE/OFDMA resource unit interpretation.
- Dependencies:
  - Linux integer/endian types (`__le16`, `__le32`), `ETH_ALEN`, and common bitfield macros.
  - Implicitly consumed by RX-path code that decodes descriptor words with `FIELD_GET`.
- Integration role:
  - This is an ABI contract between firmware/hardware and the driver. RX processing, packet classification, decap, checksum handling, monitor mode, and telemetry all depend on these exact offsets and meanings.
  - Multi-SoC variants show that descriptor ordering differs by hardware revision even when semantic fields are similar.
- Risks:
  - Any field reorder, packing change, or wrong variant selection will corrupt RX parsing.
  - Many fields are duplicated under different info-word numbers across SoCs; easy to misapply masks between `ipq8074`, `qcn9074`, and `wcn6855`.
  - Endianness matters everywhere; these structs should only be interpreted with explicit `__leXX_to_cpu`.
  - The header has several spelling inconsistencies (`FITLER`, `UPDED`, `DECASULATED` in comments/macros); harmless alone, but they increase search/use mistakes.
- Study notes:
  - Read this as a bitfield map, not business logic.
  - Group the file mentally into `attention`, `mpdu_start`, `msdu_start`, `msdu_end`, `mpdu_end`, and final full-descriptor assembly.
  - The comments are unusually rich and effectively document the RX hardware state machine.
