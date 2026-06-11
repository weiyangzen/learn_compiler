# Research: sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/dct.h

Source group: `group-001919-1e5c17198b28`
Grouped report: `Docs/researches/groups/group-001919-1e5c17198b28_research.md`

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/dct.h`
- Purpose: tiny interface for reading DCT contents.
- Important symbol: `i3c_hci_dct_get_val()` returns PID/DCR/BCR for a DCT slot.
- Integration role: only the v1 DAA path visibly depends on it.
- Study notes: the minimal API suggests DCT is read-only here and not software-managed like DAT.
