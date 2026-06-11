# Research: sources/bpf-next/drivers/nfc/mei_phy.h

Source group: `group-002924-0e11d2a3338d`
Grouped report: `Docs/researches/groups/group-002924-0e11d2a3338d_research.md`

## `sources/bpf-next/drivers/nfc/mei_phy.h`
- Purpose: public header for the shared NFC-over-MEI PHY.
- Important symbols/config: `MEI_NFC_UUID`, `MEI_NFC_HEADER_SIZE`, `MEI_NFC_MAX_HCI_PAYLOAD`; `struct nfc_mei_phy` with waitqueue, request IDs, power state, and `hard_fault`; exported `mei_phy_ops` plus alloc/free helpers.
- Integration/risk/study notes: this is the small ABI surface used by MEI-backed NFC drivers. The struct comments document the transport assumptions clearly: request/response sequencing and sticky hardware fault state matter to upper layers.
