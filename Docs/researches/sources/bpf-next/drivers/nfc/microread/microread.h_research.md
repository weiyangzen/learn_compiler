# Research: sources/bpf-next/drivers/nfc/microread/microread.h

Source group: `group-002924-0e11d2a3338d`
Grouped report: `Docs/researches/groups/group-002924-0e11d2a3338d_research.md`

## `sources/bpf-next/drivers/nfc/microread/microread.h`
- Purpose: shared header for the microread core.
- Important symbols: `DRIVER_DESC`, `microread_probe()`, `microread_remove()`.
- Integration/risk/study notes: the API intentionally exposes only transport-binding entry points; the HCI/protocol tables remain private to `microread.c`.
