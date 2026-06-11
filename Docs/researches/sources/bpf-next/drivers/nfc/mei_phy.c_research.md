# Research: sources/bpf-next/drivers/nfc/mei_phy.c

Source group: `group-002924-0e11d2a3338d`
Grouped report: `Docs/researches/groups/group-002924-0e11d2a3338d_research.md`

## `sources/bpf-next/drivers/nfc/mei_phy.c`
- Purpose: reusable NFC transport over Intel MEI bus. It implements a simple MEI-framed command protocol for HCI-based NFC clients, including version/connect handshakes, send completion tracking, and RX callback plumbing.
- Important symbols: packed wire structs `mei_nfc_hdr`, `mei_nfc_cmd`, `mei_nfc_reply`; protocol commands `MEI_NFC_CMD_*`; helpers `mei_nfc_if_version()`, `mei_nfc_connect()`, `mei_nfc_send()`, `nfc_mei_rx_cb()`; exported `mei_phy_ops`, `nfc_mei_phy_alloc()`, `nfc_mei_phy_free()`.
- Integration/risk/study notes: MEI users such as `microread/mei.c` consume this as a generic PHY. The send path waits on `recv_req_id == req_id`, so command/ack ordering is part of the transport contract. The code mixes blocking `mei_cldev_recv()` handshakes during enable with callback-driven receive afterward; transport consumers should assume single outstanding request flow.
