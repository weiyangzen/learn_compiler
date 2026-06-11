# Research: sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/cmd.h

Source group: `group-001919-1e5c17198b28`
Grouped report: `Docs/researches/groups/group-001919-1e5c17198b28_research.md`

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/cmd.h`
- Purpose: shared command/response definitions for the MIPI I3C HCI driver, independent of descriptor version.
- Important symbols: `CMD_0_TOC`/`CMD_0_ROC`/`CMD_0_ATTR`/`CMD_0_TID` are the common word-0 bits later patched by core code; `RESP_STATUS()`, `RESP_TID()`, `RESP_DATA_LENGTH()` decode completion entries.
- Interfaces: `enum hci_resp_err` defines controller-visible response codes; `struct hci_cmd_ops` is the versioned command-preparation vtable used by `core.c`; `hci_get_tid()` generates 4-bit transaction IDs from `hci->next_cmd_tid`.
- Dependencies/integration: relies on `W*_MASK/W*_BIT_` from `hci.h` and Linux `FIELD_GET`; `core.c` uses the common `CMD_0_*` flags regardless of v1/v2 formatter.
- Risks/study notes: TID space is only 4 bits and wraps aggressively; several error enum values intentionally alias each other depending on transfer type, so call sites must interpret status in context.
