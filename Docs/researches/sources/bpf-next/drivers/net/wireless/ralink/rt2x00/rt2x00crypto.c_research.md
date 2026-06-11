# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00crypto.c

Source group: `group-002851-ef5272f6c5c8`
Grouped report: `Docs/researches/groups/group-002851-ef5272f6c5c8_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00crypto.c`
- Purpose: generic hardware-crypto glue for TX descriptor population and RX/TX IV/ICV frame surgery.
- Important symbols: `rt2x00crypto_key_to_cipher`, `rt2x00crypto_create_tx_descriptor`, `rt2x00crypto_tx_overhead`, `rt2x00crypto_tx_copy_iv`, `rt2x00crypto_tx_remove_iv`, `rt2x00crypto_tx_insert_iv`, `rt2x00crypto_rx_insert_iv`.
- Dependencies: mac80211 key metadata, `skb_frame_desc`, TX/RX descriptor structs and crypto enums from the RT2X00 core.
- Integration role: shared helper layer used when devices advertise hardware crypto and when hardware strips or expects IV/EIV/MMIC/ICV differently than mac80211 buffer layout.
- Risks: frame reshaping uses `memmove`, `skb_push`, `skb_pull`, and alignment-sensitive offsets; bad header or IV lengths will corrupt buffers. AES ICV reinsertion only fills four bytes even though eight are logically present, relying on mac80211 not caring.
- Study notes: the core distinction is between copying IV for hardware use versus removing/reinserting IV from the actual skb presented back to mac80211.
