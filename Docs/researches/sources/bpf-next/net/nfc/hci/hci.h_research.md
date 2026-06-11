# Research: sources/bpf-next/net/nfc/hci/hci.h

Source group: `group-004119-c226849b3474`
Grouped report: `Docs/researches/groups/group-004119-c226849b3474_research.md`

## `sources/bpf-next/net/nfc/hci/hci.h`
- Purpose: local wire-format and queueing definitions shared across the HCI implementation.
- Important symbols: packed HCP structs `hcp_message` and `hcp_packet`; sync waiter `hcp_exec_waiter`; queued TX descriptor `hci_msg`; admin pipe payload structs; HCP header macros `HCP_HEADER`, `HCP_MSG_GET_TYPE`, `HCP_MSG_GET_CMD`; command/response opcode constants.
- Dependencies: includes `<net/nfc/hci.h>` for public HCI device types and constants.
- Integration role: provides the ABI-like internal contract between `command.c`, `core.c`, and `hcp.c`, especially for message encoding/decoding and command queue bookkeeping.
- Risks: packed structs assume exact byte layout on all call sites; the fragment marker convention uses `NFC_HCI_FRAGMENT` bitwise inversions, so header handling is easy to misread.
- Study notes: this file is the quickest map of the internal HCI protocol vocabulary used everywhere else in the directory.
