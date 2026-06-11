# Research: sources/bpf-next/drivers/nfc/microread/mei.c

Source group: `group-002924-0e11d2a3338d`
Grouped report: `Docs/researches/groups/group-002924-0e11d2a3338d_research.md`

## `sources/bpf-next/drivers/nfc/microread/mei.c`
- Purpose: MEI transport adapter for the microread HCI core.
- Important symbols: `microread_mei_probe()` allocates a shared `nfc_mei_phy` and binds the microread core using `LLC_NOP_NAME`; `microread_mei_remove()` tears it down; MEI ID table matches `MEI_NFC_UUID`.
- Integration/risk/study notes: this is purely glue around `mei_phy_ops` and `microread_probe()`. All transport semantics, fault handling, and buffering come from `mei_phy.c`.
