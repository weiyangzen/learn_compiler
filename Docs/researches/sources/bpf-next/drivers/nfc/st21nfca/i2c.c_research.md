# Research: sources/bpf-next/drivers/nfc/st21nfca/i2c.c

Source group: `group-002926-d6b14aa2276f`
Grouped report: `Docs/researches/groups/group-002926-d6b14aa2276f_research.md`

## `sources/bpf-next/drivers/nfc/st21nfca/i2c.c`
Purpose: I2C transport for ST21NFCA using a custom byte-stuffed, CRC-protected HCI LLC framing.

Important symbols/configuration: SOF/EOF byte `0x7e`, escape byte `0x7d`, frame head/tailroom, reboot command in `st21nfca_hci_platform_init`, CRC helpers, repacking logic that removes byte stuffing and validates CRC, and multi-stage read lengths `len_seq`.

Dependencies/integration: depends on `crc_ccitt`, `nfc_hci_recv_frame`, SHDLC LLC naming, and the HCI core probe path `st21nfca_hci_probe`.

Risks/study notes: receive logic is the most intricate part of this subset. It reconstructs frames across multiple IRQ-driven reads without an explicit size field and retries CRC failures because RF/SWP activity can corrupt I2C transfers. `pending_skb` lifecycle and `hard_fault` propagation are central to failure analysis.
